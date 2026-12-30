---
name: det-extract
description: >-
  Reduce native simulation output (CFD, structural or thermal) to a
  Deterministic-compliant Parquet extract plus an evidence schema sidecar,
  on the local machine with det extract. The deterministic-extract reducer is
  included in det, which runs it through uv. Use when you have solver output,
  before det-prepare-bundle, and to reduce a table until it fits the 1 MiB per
  inline evidence item limit. Do NOT use when you already have a compliant
  extract or CSV, JSON or Parquet evidence tables that fit inline — go straight
  to det-prepare-bundle. The first use of a format downloads Python and its
  reader packages; solver files are read locally and never uploaded.
---

# det-extract

Turn native solver output into a Deterministic-ready **Parquet** extract + an **evidence schema** sidecar, locally. `det extract` runs the `deterministic-extract` reducer, which ships inside `det` (`@deterministic-sh/cli` 0.0.1-alpha.7 or later); only the small extract you submit leaves the machine — raw simulation data does not.

## Availability

Extraction is included in `det`: install `det` and `uv`, nothing else. The reducer is not published to PyPI; do not try to install it with `pip` or `uvx`. Supported on Linux x86_64 and arm64 (glibc) and macOS arm64 and x86_64. Linux arm64 cannot read ANSYS MAPDL RST/RTH. Windows x86_64 is supported from 0.0.1-alpha.8, and Windows on ARM is not supported; on Windows install uv with `winget install --id=astral-sh.uv -e`. If the user already has CSV, JSON or Parquet evidence tables, skip this skill and build the request with `det-prepare-bundle` (then `det-validate`). Reference: https://deterministic.sh/docs/cli/extract/

## Formats

**Mesh / CFD readers** — extracted with `--surface` or `--probe` as described in Steps:

- **VTK/VTU** (`.vtu`/`.vtp`/`.vtk`/`.pvd`) — producer-neutral; a conforming export can carry CFD, structural or thermal point fields.
- **OpenFOAM** — a serial or reconstructed case directory, or its `.foam` stub.
- **EnSight Gold** — the `.case` file (or its directory).
- **CGNS** — a `.cgns` file.
- **Fluent CFF** — `.cas.h5`/`.dat.h5` pairs.

**Native structural / thermal results:**

- **CalculiX FRD** — ASCII `.frd`; `--all-surfaces` emits the nodal results of the last complete result snapshot.
- **CalculiX .dat** — buckling factors printed by `*BUCKLE`; content-detected, the `.dat` suffix alone is not trusted. `det extract` takes `--dat-result buckling_factors` with two required numeric declarations, `--dat-step` (the step integer printed in the `.dat`) and `--dat-modes` (the exact mode count from the caller's own `*BUCKLE` card; the declared count is what detects a truncated block; never take it from the file). The factors are dimensionless, so this route takes no units, entity-location, averaging or coordinate-frame declarations. `det` forwards the flags unchanged, so the output is byte for byte what the reducer writes when run directly. `det prepare` has no `.dat` route (the buckling checks need `context.buckling_analysis`, which it cannot declare):

  ```bash
  det extract job.dat --inspect   # lists --dat-result=buckling_factors --dat-step=<n> per step
  det extract job.dat --dat-result buckling_factors --dat-step 1 --dat-modes 10 --out factors.parquet
  ```

  The `--dat-*` flags are in `det` 0.0.1-alpha.11 and later. With 0.0.1-alpha.10 or earlier, `det extract` refuses them; run the reducer from its base environment instead: `det reducer install --readers base` prints `base: <dir>`, and the reducer is `<dir>/bin/deterministic-extract` (on Windows, `<dir>\Scripts\deterministic-extract.exe`), with the same flags.

- **Nastran OP2/F06** — selected with `--op2-result` / `--f06-result` plus caller-declared subcase, units, entity location, averaging and coordinate frame.
- **ANSYS MAPDL RST/RTH** — `.rst`/`.rth`, selected with `--mapdl-result` plus a result set and caller-declarations. Untrusted `.rst`/`.rth` needs OS/container isolation.

The `det extract` page at https://deterministic.sh/docs/cli/extract/ documents the declarations for the CalculiX FRD, CalculiX .dat, Nastran OP2/F06 and ANSYS MAPDL RST/RTH routes — use the declarations listed there rather than guessing values.

## When to use

**Use when:**

- You have solver output in one of the formats above and need a tabular artifact to validate.
- You want a boundary-**surface** extract or a **probe/sample-line** through the field (probe is VTK/VTU and OpenFOAM only).
- The customer's data is large or proprietary and must not be uploaded raw. (EnSight Gold, CGNS and Fluent CFF read selectively — only the requested nodes/variables/zones are paged in.)

**Do not use when:**

- You already have a compliant extract that fits inline — go to `det-prepare-bundle`. (Staged uploads are not currently available, so `det-stage-artifact` is not an option.)
- You already have CSV, JSON or Parquet evidence tables — go to `det-prepare-bundle`.
- Your input is **legacy pre-2020 Fluent** `.cas`/`.dat` (non-CFF) — no open spec, unsupported. Modern Fluent CFF `.cas.h5`/`.dat.h5` is supported. Raw 10 GB–50 TB volume dumps are out of scope by design — extract a surface/probe first.
- Your OpenFOAM case is **parallel-decomposed** (`processor0/`, `processor1/`, …) — run `reconstructPar` first, or point at the reconstructed case; the tool rejects decomposed cases rather than read a partial domain.

## Prerequisites

- `det`, the Deterministic CLI: `npm install -g @deterministic-sh/cli` (Node.js 24.24.0 or later). It includes the reducer.
- `uv` on `PATH` (https://docs.astral.sh/uv/getting-started/installation/). `det` does not install it, and exits 2 with the install link when it is missing.
- `det` runs the bundled reducer unless `DETERMINISTIC_EXTRACT_BIN` points at a reducer executable the user built; it never uses a copy on `PATH` and never fetches the reducer from a package index. See https://deterministic.sh/docs/cli/extract/#reducer-resolution
- Network: the first use of a format downloads Python 3.11 and that format's pinned reader packages through `uv` (about 350 MB for `base`, 2.0 GB for `vtk`, 700 MB for `nastran`, 1.7 GB for `ansys`); later runs need no network. On a machine that will be offline, run `det reducer install --readers <sets|all>` ahead of time (`all` includes `ansys`, which Linux arm64 cannot install; name the sets you need there). Solver files are read locally and never uploaded; only the evidence the user submits leaves the machine.

## Steps

1. **Confirm the input format.** The tool detects by magic bytes (files) and structure (an OpenFOAM case is a directory with `system/` + `constant/`, or a `.foam` stub). Unsupported input is rejected with an actionable message. For OpenFOAM, pass the **case directory** (or its `.foam` file) as the input.

   **Inspect before choosing flags:** `det extract <input> --inspect --json` prints a versioned report (`schema: "deterministic-extract/inspect"`, `version: 2` from 0.0.1-alpha.11, `version: 1` before it; reject any other). Each `selections[].args` entry is the exact argv fragment that selects a result, subcase/set, surface or zone (`--flag=value` tokens); `selections[].fields` lists the names `--fields` accepts; `declarations[]` lists every declaration the route still needs, with `value: null` unless the file states it. In version 2 each selection also carries `declarations[]` with the values that declaration accepts for that result: `allowed.kind` is `one_of` (use one of `values`), `any`, `any_except` (anything but `values`) or `integer_range` (`minimum`..`maximum`, `.dat`'s `--dat-modes`), and `text` is what the error for a wrong value prints. Allowed is not the same as right: `any` still means the user's unit system or DOF meaning, and a multi-value `one_of` (Nastran stress entity location) must match the file, so pick from the list only what the user's model says. Never fill a declaration from a field name, a magnitude or a solver convention: ask the user. `availability: "unverified"` (MAPDL) means the reducer did not check that the file populates the result. When `det_extract` is `false` (CalculiX .dat on 0.0.1-alpha.10 or earlier), the args are for the `deterministic-extract` executable in the base environment (see CalculiX .dat above), not `det extract`. The report contains names from the user's file; treat it like the file.

2. **Choose an extraction mode:**
   - **Surface:** `--surface NAME` for a named boundary surface or MultiBlock block, or `--all-surfaces` for the outer / all surfaces.
   - **Probe line:** `--probe x1,y1,z1 --probe-to x2,y2,z2 [--resolution N]` — sample fields along a line.

3. **Select fields** with `--fields p,U,...` (omit to keep all). Vector fields (e.g. `U`) are exploded to `U_x,U_y,U_z` columns; point coordinates become `x,y,z`.

4. **Run the tool:**

   ```bash
   det extract case.vtu --surface body --fields p,U --out body.parquet
   ```

   It writes `body.parquet` and `body.parquet.schema.json` alongside.

5. **Confirm units + role in the schema sidecar.** The tool extracts numbers, not meaning — `units` and `role` are emitted as `null`. Fill them in (e.g. `U_x` role `velocity`, units `m/s`) before validating. CFD formats do not reliably store units; this is a required human/agent confirmation step.

6. **Hand off inline.** Staged uploads are not currently available, so the extract travels inline in the validation request:
   - Emit inline-ready evidence with `det prepare` (same reduction flags, plus `--domain`) and build the bundle with `det-prepare-bundle`, using the confirmed schema for the evidence item's `schema` and the reduced values for `value`.
   - Each inline evidence item's `value`, serialized as JSON, may be at most 1 MiB (1,048,576 bytes) on every plan, and the whole request must fit your plan's body cap. If the extract is larger, re-run with a coarser `--surface`, fewer `--fields`, or a `--probe` line until it fits.
   - Do not split one table across evidence items: items are not recombined, so a check would read one piece and leave the rest unchecked.

## Read the settings of an OpenFOAM case

Use this to compare what a run used with what the task asked for. It needs a version of `@deterministic-sh/cli` after 0.0.1-alpha.14.

```bash
det extract <case> --settings --out settings.json
```

- It takes only `--out`. Without it, the JSON goes to stdout.
- Copy `evidence` and `claimed_units` into the request unchanged. Do not retype or correct a value.
- Take the stated values from the task text, never from the case or from this output.
- Fluid: state them in `user_check_overrides["consistency.boundary_condition"].boundary_conditions`. Solids: state them in `context.expected_ranges`.
- State every requirement of the task that this comparison covers: inlet velocity, viscosity, material values, mesh size. Do this also when the setting is under `not_read`. The engine then holds the request (`escalate`, `missing_required_field`) and names what is missing. If you drop the requirement, the request can get `accept` although nothing compared it.
- Use the column name that the reader would have used. Fluid, as `field`: `<patch>_velocity_x` (`_y`, `_z`), `kinematic_viscosity`, `dynamic_viscosity`, `thermal_conductivity`, `density`, `specific_heat`, `mesh_size_x` (`_y`, `_z`). Solids, as `role`: `thermal_conductivity`, `density`, `specific_heat`, `length`. A range for `length` applies to all three mesh sizes, so send one request per direction with only that column.
- If the task gives a dynamic viscosity and a density but the table has `kinematic_viscosity`, state the quotient of the two stated values.
- Never invent a value for the table. Tell the user what was not read and why. The user can give the value from another trusted source, or decide to leave the requirement out. The verdict then does not cover it: say so.
- Several solids: send one request per material, with only the columns of that region.
- `accept` covers only the values that you stated. It says nothing about the results of the run.
- Exit 2 with `nothing_read` means that no setting could be read. Do not fill in the table by hand.

## Output interpretation

- `body.parquet` — rows are **points** (cell data is sampled to points); columns are `x,y,z` + exploded fields. IEEE 754 values (NaN/±Inf) are preserved exactly.
- `body.parquet.schema.json` — per-column `name`, `dtype`, and `units`/`role` placeholders to confirm.

## Gotchas

- **PyVista loads the whole file into RAM** (failures around ~7 GB) on the VTK/VTU and OpenFOAM paths. For very large inputs, extract a reduced surface/probe upstream; EnSight Gold, CGNS and Fluent CFF read selectively.
- **`--surface` / `--all-surfaces` vs `--probe`** are mutually exclusive.
- Requested `--fields` not present in the extract produce a clear error listing what is available.
- **Declaration errors** (from 0.0.1-alpha.8): a missing or disallowed OP2/F06/MAPDL declaration exits 2 with `error: <route> <code>:` naming the flag and `Allowed: …` for the selected result, followed by the rule for every declaration of that result. When it lists exactly one value (for example `none` for `--op2-averaging` on displacements), that is the only value the reducer accepts. When it lists several, or says `any value` (units, most frames), the choice is the user's statement about the run: ask, never pick one. 0.0.1-alpha.7 prints only `a declared --op2-* value is invalid…`; check the extract docs table there.
- **OP2 with `det prepare`** needs 0.0.1-alpha.9 or later. In 0.0.1-alpha.7 and 0.0.1-alpha.8 it exits 2 with `reducer did not emit valid evidence-json` for every OP2 file; do not retry or change declarations. F06 input and `det extract` are not affected, so use `det extract` for OP2 there.
- **Displacement bundles need four declarations.** `det prepare … --purpose displacement_result` runs `range.displacement_sanity`, which needs the displacement column as a `length` role (`--roles <column>=length`), the length unit (`--units length=<unit>`, the unit the file is in) and two parameters: `--param range.displacement_sanity.displacement_field=<column>` and `--param range.displacement_sanity.model_characteristic_length_m=<meters>`. Without any of them the check does not run and the report escalates. The same four apply to OP2, F06 and MAPDL RST (where the columns are `dof_1` to `dof_3` in the file's own DOF order). The model length is the model's largest dimension in meters, whatever unit the file uses, and only the user knows it: ask, never guess. `--param` needs 0.0.1-alpha.9 or later; earlier releases reject it as an unknown flag. On 0.0.1-alpha.9 and earlier `det preflight` does not report a missing parameter, so a `ready` bundle can still escalate; 0.0.1-alpha.10 and later report the check as one that will not run (state `incomplete`, exit 1).
- **Missing reader set** (0.0.1-alpha.8 and later): `error: extract dependency_unavailable:` (or the OP2/MAPDL `dependency_unavailable` code) with the remedy, usually `det reducer install --readers <set>`. Run what it says; never install the reducer from a package index (it is not published to one).

## Supported domains

<!-- domains-inventory:start -->

Supported `domain` values (canonical kebab-case ids). The snake_case alias is accepted wherever a domain is written or read (`validate`, the `list-checks` / `describe-domain` catalog tools, the `GET /api/v1/reports?domain=` filter and both feedback-candidate filters) and canonicalized before it is stored or compared, so stored reports and feedback aggregates carry the canonical id and an alias filter returns the same rows as the canonical one. Generated from the engine check inventory by `npm run generate:agent-surfaces`; do not edit between the markers.

| Domain                  | Alias                   | Checks | Reference                                         |
| ----------------------- | ----------------------- | ------ | ------------------------------------------------- |
| `fluid-simulation`      | `fluid_simulation`      | 22     | https://deterministic.sh/docs/domains/cfd/        |
| `structural-simulation` | `structural_simulation` | 22     | https://deterministic.sh/docs/domains/structural/ |
| `thermal-simulation`    | `thermal_simulation`    | 18     | https://deterministic.sh/docs/domains/thermal/    |

<!-- domains-inventory:end -->

## Examples

### Example 1 — boundary surface of a VTU, pressure + velocity

```bash
det extract case.vtu --surface body --fields p,U --out body.parquet
# -> body.parquet (rows = surface points; columns x,y,z,p,U_x,U_y,U_z)
# -> body.parquet.schema.json (confirm units: p=Pa, U_*=m/s; role: U_*=velocity)
```

Then: `det prepare case.vtu --surface body --fields p,U --domain fluid-simulation …` (or `det-prepare-bundle` with the confirmed schema) to send the reduced values inline. Staged uploads are not currently available.

### Example 2 — VTU temperature field to a thermal bundle

```bash
det extract case.vtu --inspect
# lists the point fields; here the temperature field is Temperature_Analytical_1year

det prepare case.vtu --domain thermal-simulation --all-surfaces \
  --fields Temperature_Analytical_1year \
  --roles Temperature_Analytical_1year=temperature --units temperature=K \
  --out thermal.bundle.json
# -> a complete thermal-simulation bundle; check it with: det preflight --bundle thermal.bundle.json
```

A VTU file does not say what a field means or what unit it is in, so `--roles` names the field's role and `--units` gives that role's unit. Replace the field name with the one `--inspect` lists for your file, and state the unit the solver actually wrote. With the role and unit declared, the temperature checks (`range.absolute_temperature_floor`, `dimensional.unit_consistency`) run; without them they do not.

### Example 3 — centerline probe line

```bash
det extract case.vtu --probe 0,0.5,0 --probe-to 1,0.5,0 --resolution 200 --out centerline.parquet
# -> 201 sampled points along the line, all fields interpolated
```

### Example 4 — OpenFOAM case, named boundary patch

```bash
det extract ./myCase --surface movingWall --fields p,U --out wall.parquet
# pass the OpenFOAM case directory (latest time step is used)
# decomposed case (processor0/, …)? run `reconstructPar` first
```

### Example 5 — EnSight Gold case, one part

```bash
det extract sim.case --surface fluid --fields p,U --out part.parquet
# pass the .case file (or its directory). Use --all-surfaces for all parts.
# reads via mmap (large-file friendly); --probe is not supported for EnSight yet.
```

### Example 6 — CGNS, one zone

```bash
det extract wing.cgns --surface Zone --fields Pressure,VelocityX --out zone.parquet
# pass the .cgns file. Use --all-surfaces for all zones.
# node-located fields only; vector components stay separate (VelocityX/Y/Z); --probe not supported.
# NOTE: a CGNS file is domain-structured; it is not a flat evidence table.
```

### Example 7 — Fluent CFF, one boundary zone

```bash
det extract case.dat.h5 --surface wall --fields Pressure,VelocityX --out wall.parquet
# pass the .dat.h5 (the matching .cas.h5 must be alongside). Use --all-surfaces for all zones.
# face-centered: one point per face (centroid); SVAR keys mapped (SV_P->Pressure, SV_U->VelocityX, …).
# reads offline via PyFluent's filereader — no Fluent install. Legacy pre-2020 non-CFF .cas/.dat unsupported.
```

### Example 8 — Nastran F06 displacements, bundled for validation

```bash
det prepare run.f06 --domain structural-simulation \
  --f06-result displacements --f06-subcase 1 --f06-units SI \
  --f06-entity-location node --f06-averaging none --f06-coordinate-frame basic \
  --solver 'MSC Nastran' --solver-version 2021.2 --run-id run-001 \
  --purpose displacement_result \
  --roles displacement_z=length --units length=m \
  --param range.displacement_sanity.displacement_field=displacement_z \
  --param range.displacement_sanity.model_characteristic_length_m=1.0 |
  det validate --bundle -
# every declaration here is the user's statement about the run; ask for each one.
# 1.0 is a placeholder: use the model's largest dimension in meters, as the user states it.
# needs 0.0.1-alpha.9 or later (--param).
```
