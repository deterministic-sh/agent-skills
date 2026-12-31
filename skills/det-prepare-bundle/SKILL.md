---
name: det-prepare-bundle
description: >-
  Assemble a valid Deterministic ValidationRequest JSON bundle from simulation
  context. Use when an agent needs to prepare a bundle before calling
  det-validate, when it has simulation output files but no pre-built bundle,
  or when it needs to infer domain and context fields from file extensions and
  solver metadata. For a native solver file, start with `det prepare`
  (det-extract), which builds the bundle in one command; assemble by hand when
  the evidence is already CSV, JSON or Parquet. Do NOT use when the bundle is already fully formed — go
  directly to det-validate. Do NOT use to actually submit the request; this
  skill is local-only and produces no network traffic.
---

# det-prepare-bundle

Assemble a `ValidationRequest` JSON bundle from available simulation context, inferring fields where possible and declaring provenance for every inferred value.

## Start here: a solver file goes through `det prepare`

If the input is a native solver file (VTK/VTU, OpenFOAM, EnSight, CGNS, Fluent CFF, CalculiX `.frd`, Nastran `.op2`/`.f06`, MAPDL `.rst`/`.rth`), do not assemble the bundle by hand. One command reduces the file and writes a complete bundle:

```bash
det prepare case.vtu --domain fluid-simulation --surface body --fields p,U --out bundle.json
```

`det-extract` has the flags, the declarations each format needs and worked examples; the reference is https://deterministic.sh/docs/cli/prepare/. `det prepare` needs `uv` and downloads a format's readers on first use. Check the result with `det preflight --bundle bundle.json` (offline, no key), then hand it to `det-validate`.

Assemble by hand, with the steps below, when the evidence is already in CSV, JSON or Parquet tables, or when the bundle needs something `det prepare` cannot express (several evidence items, hand-written claims, reference or baseline data).

## When to use

**Use when:**

- You have simulation output files but no pre-built bundle.
- You need to infer `domain`, `context`, or `mode` from file extensions, config files, or solver output.
- You are about to call `det-validate` and want a validated, well-formed bundle first.

**Do not use when:**

- The bundle JSON is already complete and passes schema — go straight to `det-validate`.
- You are looking for a way to upload large evidence files: staged uploads (`det-stage-artifact`) are not currently available. Reduce the evidence with `det-extract` until each item fits the inline limit, then come back here.

## Prerequisites

- Hand assembly needs no network access and no extra tools. The `det prepare` route above needs `uv`, and the first use of a format downloads its readers.
- `ValidationRequest` reference: the body shape at https://deterministic.sh/docs/api/validate/, and the concepts at https://deterministic.sh/docs/concepts/.

## Supported domains

<!-- domains-inventory:start -->

Supported `domain` values (canonical kebab-case ids). The snake_case alias is accepted wherever a domain is written or read (`validate`, the `list-checks` / `describe-domain` catalog tools, the `GET /api/v1/reports?domain=` filter and both feedback-candidate filters) and canonicalized before it is stored or compared, so stored reports and feedback aggregates carry the canonical id and an alias filter returns the same rows as the canonical one. Generated from the engine check inventory by `npm run generate:agent-surfaces`; do not edit between the markers.

| Domain                  | Alias                   | Checks | Reference                                         |
| ----------------------- | ----------------------- | ------ | ------------------------------------------------- |
| `fluid-simulation`      | `fluid_simulation`      | 22     | https://deterministic.sh/docs/domains/cfd/        |
| `structural-simulation` | `structural_simulation` | 22     | https://deterministic.sh/docs/domains/structural/ |
| `thermal-simulation`    | `thermal_simulation`    | 18     | https://deterministic.sh/docs/domains/thermal/    |

<!-- domains-inventory:end -->

## Steps

1. **Scan available files.** List extensions and filenames in the working directory or the directory specified by the caller.

2. **Infer domain.** Match the solver output to a domain from Supported domains:
   - OpenFOAM (`.foam`), EnSight, CGNS, Fluent CFF (`.cas.h5`/`.dat.h5`) → `fluid-simulation`
   - `.frd` and `.rst`/`.rth` → `structural-simulation` or `thermal-simulation`, decided by the solver/result context (a thermal solve writes temperatures; a static or modal solve writes stresses or modes)
   - `.op2`/`.f06` → `structural-simulation`
   - `.vtk`/`.vtu` → any supported domain, decided by the solver/result context
   - A bare `.dat` never determines the domain: CalculiX `.dat` is content-detected, and the same suffix is shared by unrelated solver and text files.
   - If no match, or the context does not resolve it, ask the caller to specify `domain` explicitly before continuing.
   - These native solver formats reach a bundle only as an extract from the `deterministic-extract` reducer included in `det` (`det-extract`; needs `uv`, and the first use of a format downloads its readers); a caller who already has CSV, JSON or Parquet evidence tables uses those instead.

3. **Set `mode`.** Use `instant` by default. Switch to `flag` only if the caller explicitly requests reviewer escalation. Do not use `gate` (reserved, rejected at service time).

4. **Infer `context` fields** from solver config, log files, or filenames. For each field you infer rather than read directly, record a `context_provenance` entry. For a fluid bundle, ask the caller to confirm the flow type (see [Flow type](#flow-type-for-fluid-bundles)).

5. **Collect `evidence` items.** For each result file:
   - Assign a short, stable `id` (e.g. `centerline_velocity`).
   - Set `kind` to `table`, for a single curve too. No check reads a `series` item, so nothing in it would be checked.
   - Set `role`: one of `primary_result` (main output), `derived_state` (residuals, convergence history), `reference` (published/expected data), or `baseline` (comparison baseline).
   - Set `format`: `json` for inline values; `csv`, `parquet`, or `hdf5` for file-backed artifacts. Omit `format` to let the engine detect it from byte signature (the engine reads the first 1024 + last 16 bytes).
   - Keep every `value` inline. Each item's `value`, serialized as JSON, may be at most 1 MiB (1,048,576 bytes) on every plan, and the whole bundle must fit the caller's plan body cap (2 MiB on Free, 4 MiB on Team, 10 MiB on Scale). For a larger table, reduce it with `det-extract` (coarser surface, fewer fields, a probe line). Do not split one table across items: items are not recombined, so a check reads one piece and leaves the rest unchecked. Staged uploads are not currently available, so a `uri` reference is not an option.

6. **Formulate `claims`.** Each claim needs:
   - A unique `id`.
   - `kind`: `range`, `invariant`, `comparative`, `temporal`, or `consistency`.
   - `subject`: dot-path into the evidence item (e.g. `centerline_velocity.u`).
   - `expectation`: a plain English statement of what should hold.

7. **Build `context_provenance` array.** Include one entry per field you inferred (not read directly from a config file or the caller). See admitted paths below.

8. **Validate the bundle.** Check the constructed object against `ValidationRequestSchema`. Fix any `fieldErrors` before returning.

9. **Return the bundle JSON** to the caller for review or direct handoff to `det-validate`.

## State the problem next to the result

Most checks read only the results, so they cannot notice a run that solved the wrong problem. When the caller has a problem statement, build one more small bundle that compares what the run reported with what the problem says. Full examples and outcomes: https://deterministic.sh/docs/concepts/state-the-problem/.

- Use one table with one row and `role: primary_result`, in its own bundle. `consistency.boundary_condition` reads only the first primary table.
- Read each reported value from the results (outlet mass flow, last position) or from the solver's material settings (viscosity, conductivity). **Never copy the stated value into the table**: it would always pass and prove nothing. If you cannot read a value from the run, leave it out of the table, but still state the requirement: the engine then holds the bundle (`escalate`) and names what is missing. Tell the caller. Only the caller may decide to drop a requirement, and the verdict then does not cover it.
- Take the stated value from the caller's problem statement. If a value is not stated, ask; do not guess it.
- Ask the caller for the tolerance, or say which one you chose. It is absolute, in the column's unit. For a length, allow at least half a cell.
- An `accept` means that these values agree, not that the setup is right.

Fluid flow (`fluid-simulation`), with columns `outlet_mass_flow`, `outlet_position` and `viscosity_used`:

```json
{
  "user_check_overrides": {
    "consistency.boundary_condition": {
      "boundary_conditions": [
        { "field": "outlet_mass_flow", "edge": "end", "expected_value": 0.012, "tolerance": 0.00012 },
        { "field": "outlet_position", "edge": "end", "expected_value": 0.5, "tolerance": 0.005 },
        { "field": "viscosity_used", "edge": "end", "expected_value": 0.000018, "tolerance": 0.00000018 }
      ]
    }
  }
}
```

Heat transfer (`thermal-simulation`), with one column of role `thermal_conductivity`. Build one bundle per material: a range wide enough for two materials also accepts them swapped.

```json
{
  "context": {
    "expected_ranges": [
      { "role": "thermal_conductivity", "min": 160, "max": 174, "unit": "W/(m*K)" }
    ]
  }
}
```

## Parameter inference heuristics

| Signal                                                | Inferred field                           | Notes |
| ----------------------------------------------------- | ---------------------------------------- | ----- |
| `steady` in solver name or `steadyState` time scheme  | `context.time_basis` = `steady`          |       |
| `transient` or `pimple`/`piso` in solver name         | `context.time_basis` = `transient`       |       |
| `fvSolution`, `blockMesh`, `snappyHexMesh`            | `context.method` = `FVM`                 |       |
| `μ` / `nu` value found in `transportProperties`       | `context.parameters.kinematic_viscosity` |       |
| `ρ` / `rho` value found in `thermophysicalProperties` | `context.parameters.density`             |       |

## Limits: never invent one

An acceptance limit you send (`allowable_stress_pa`, `displacement_fraction_limit`, `required_load_factor`, `damage_limit`, `temperature_limit_k`) can pass or fail its check, and the report labels it as the caller's. The engine cannot know that you made it up unless you say so.

- Take every limit from the user or from a document the user named. Say which one you used and where it came from.
- If a limit is missing, say so and ask. Do not estimate one, take a typical value, or change one to get an `accept`.
- State who chose each limit. Send an object in place of the number: `"allowable_stress_pa": { "value": 80000000, "origin": "document", "reference": "STR-0001 rev A" }`. The optional `reference` names the document and is accepted only with `document`.
- Declare `ai_model` when you chose or estimated the value. Never declare `person` or `document` unless a person or a named document gave you the value. The check cannot pass or fail on a limit declared `ai_model`: such a result becomes `uncertain`. Details: https://deterministic.sh/docs/concepts/report-format/#who-chose-the-limit.
- Declare `context.material_id` when the user states the material. Without a known material, nothing independent tests a stress or temperature limit.

## Flow type for fluid bundles

`context.operating_regime` must be one of three names. Two range checks take their limits from it.

| `context.operating_regime` | Use it for                                                         |
| -------------------------- | ------------------------------------------------------------------ |
| `internal_pipe_flow`       | Flow inside pipes, ducts and closed channels, below 50 m/s         |
| `external_aerodynamics`    | Subsonic air flow around a body                                    |
| `atmospheric_water_flow`   | Open-channel or low-pressure water flow, near atmospheric pressure |

- Decide it from the geometry, not from the turbulence model. Laminar or turbulent is not a flow type; put it in `scenario`.
- **Ask the caller to confirm it.** A flow type you inferred needs an `llm_inferred` entry, and the engine then holds the result (`escalate`) whatever the checks find. A flow type the caller stated or confirmed needs no entry.
- If none fits (a closed cavity, supersonic flow), tell the caller. The range checks cannot run and the result is held. Do not declare the nearest name to get an `accept`.
- For structural and thermal bundles the field is free text.

## `context_provenance` — admitted paths and tags

When a field value was inferred by you (the agent) rather than explicitly provided by the caller or directly parsed from a config file with no ambiguity, declare it.

**Admitted paths** (any other path is rejected with `400 invalid_context_provenance_path`):

| Category            | Paths                                                                                                          |
| ------------------- | -------------------------------------------------------------------------------------------------------------- |
| Verdict-affecting   | `context.method`, `context.operating_regime`                                                                   |
| Descriptive         | `context.scenario`, `context.time_basis`                                                                       |
| Physical parameters | `context.parameters.dynamic_viscosity`, `context.parameters.kinematic_viscosity`, `context.parameters.density` |

**Tags:**

- `llm_inferred` — you derived the value from heuristics or pattern matching.
- `llm_normalized` — the caller stated a value but you converted or canonicalized it (e.g. "steady-state" → `steady`).

**NOT admitted for provenance** (do not declare provenance entries for these):

- `context.fluid_id`
- `context.result_source`
- `context.claimed_units.*`
- Any path not in the admitted set above.

At most 32 entries. Same-path entries must agree on `tag`; conflicting-tag duplicates are rejected. Same-tag duplicates collapse silently.

## File denylist

Never include any of the following in `evidence.value` or reference them in a bundle:

- `.env`, `*.env.*`
- `*.pem`, `*.key`, `*.crt`, `*.p12`, `*.pfx`
- `credentials.json`, `secrets.json`, `*.secret`
- SSH private keys (`id_rsa`, `id_ed25519`, etc.)
- Any file whose name contains `secret`, `password`, `token`, or `credential`

If a file on the denylist appears to contain simulation data, ask the caller to rename or extract the relevant data to a neutral file first.

## Output interpretation

The bundle is ready when:

- `ValidationRequestSchema` parse succeeds with no `fieldErrors`.
- All inferred fields have a corresponding `context_provenance` entry.
- No denylist files are referenced.
- Each evidence item's serialized `value` is ≤ 1 MiB, and the total JSON fits the caller's plan body cap (if not, reduce the evidence with `det-extract`).

## Examples

### Example 1 — OpenFOAM laminar pipe flow, flow type confirmed

The caller confirmed that this is flow inside a pipe, so `operating_regime` needs no provenance entry. The time basis was inferred from the solver name, so it does; it does not affect the verdict. This bundle is accepted.

```json
{
  "version": "0.1",
  "domain": "fluid-simulation",
  "mode": "instant",
  "result_source": "openfoam-2406",
  "context": {
    "scenario": "pipe-re1000",
    "method": "FVM",
    "operating_regime": "internal_pipe_flow",
    "time_basis": "steady",
    "fluid_id": "water_liquid",
    "claimed_units": {
      "length": "m",
      "velocity": "m/s"
    }
  },
  "context_provenance": [
    { "path": "context.time_basis", "tag": "llm_inferred" }
  ],
  "evidence": [
    {
      "id": "velocity_profile",
      "kind": "table",
      "role": "primary_result",
      "format": "json",
      "schema": {
        "r": { "type": "number", "role": "length" },
        "u": { "type": "number", "role": "velocity" }
      },
      "value": [
        { "r": 0.0, "u": 0.1 },
        { "r": 0.005, "u": 0.075 },
        { "r": 0.01, "u": 0.0 }
      ]
    }
  ],
  "claims": [
    {
      "id": "c1",
      "kind": "range",
      "subject": "velocity_profile.u",
      "expectation": "velocity stays within the bounds for pipe flow"
    }
  ]
}
```

### Example 2 — Fluent turbulent pipe flow, flow type inferred

The solver log shows `nu = 1.5e-5 m²/s` and the mesh is labeled `pipe-Re12000`. Kinematic viscosity was read directly from the config, so it does not need a provenance entry. The flow type was inferred from the mesh label, so it does. **This bundle is held (`escalate`) for that reason alone**; with the caller's confirmation, remove the entry and it is accepted.

```json
{
  "version": "0.1",
  "domain": "fluid-simulation",
  "mode": "instant",
  "result_source": "ansys-fluent-2024r1",
  "context": {
    "scenario": "pipe-re12000",
    "method": "FVM",
    "operating_regime": "internal_pipe_flow",
    "time_basis": "steady",
    "parameters": {
      "kinematic_viscosity": 1.5e-5
    },
    "claimed_units": {
      "length": "m",
      "velocity": "m/s"
    }
  },
  "context_provenance": [
    { "path": "context.operating_regime", "tag": "llm_inferred" }
  ],
  "evidence": [
    {
      "id": "axial_velocity_profile",
      "kind": "table",
      "role": "primary_result",
      "format": "json",
      "schema": {
        "r": { "type": "number", "role": "length" },
        "u": { "type": "number", "role": "velocity" }
      },
      "value": [
        { "r": 0.0, "u": 2.25 },
        { "r": 0.025, "u": 2.02 },
        { "r": 0.045, "u": 1.58 },
        { "r": 0.05, "u": 0.0 }
      ]
    }
  ],
  "claims": [
    {
      "id": "c1",
      "kind": "range",
      "subject": "axial_velocity_profile.u",
      "expectation": "axial velocity stays within the bounds for pipe flow"
    }
  ]
}
```

Note: the velocity profile goes inline in `value` (abbreviated here). Staged uploads via `det-stage-artifact` are not currently available, so an `r2-artifact://` `uri` cannot be used; reduce a long profile until the item fits the 1 MiB inline limit.
