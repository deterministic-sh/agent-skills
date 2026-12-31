---
name: det-validate
description: >-
  Submit a simulation evidence bundle to Deterministic for structured
  validation and receive a verdict with per-check results. The primary skill
  for any validation workflow. Use when an agent has simulation results to
  verify, when it needs to check physical plausibility, when it needs an
  auditable receipt for a validation run, or when another agent asks it to
  validate simulation output. Supports CLI, HTTP, and MCP transports; prefers
  CLI when available. Evidence goes inline: each evidence item is limited to
  1 MiB on every plan, and staged uploads (det-stage-artifact) are not currently
  available, so reduce larger tables with det-extract first.
---

# det-validate

Submit a `ValidationRequest` bundle to Deterministic and interpret the resulting report.

## When to use

**Use when:**

- You have a simulation evidence bundle (or can construct one) and need a verdict.
- You need physical plausibility checks, regime classification, or claim verification.
- You need an auditable `reportId` to attach to a simulation run record.

**Do not use when:**

- An evidence table is over the inline limit (1 MiB per evidence item, on every plan): reduce it with `det-extract` first. Staged uploads (`det-stage-artifact`) are not currently available, and splitting one table across items does not help because items are not recombined.
- You only need to assemble the bundle, not submit it — use `det-prepare-bundle`.
- You want to retrieve a previously run report — use `det get report <id>` (`det-read-report`) or `GET /api/v1/reports/:id`.

## Prerequisites

- **CLI**: `det` binary available on `PATH`; API key in `DETERMINISTIC_API_KEY` or configured via `det auth login`.
- **HTTP**: API key (starts with `det_`) as `Authorization: Bearer det_…`.
- **MCP**: OAuth access token with the `validate` scope; server at `https://<host>/mcp`.

## Transport selection

1. **CLI preferred** — use `det validate` if the `det` binary is available and the bundle is on disk. Handles auth, error mapping, and pretty output automatically.
2. **HTTP** — use `POST /api/v1/validate` when the CLI is unavailable or the caller is making a programmatic API call.
3. **MCP** — use the `validate` tool when operating inside a host that has the Deterministic MCP server configured (Claude desktop, ChatGPT, VS Code Copilot).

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

### CLI path

```bash
det validate --bundle <path> [flag overrides]
```

Override flags apply on top of the bundle JSON:

| Flag                 | Wire path                  |
| -------------------- | -------------------------- |
| `--domain`           | `domain`                   |
| `--mode`             | `mode`                     |
| `--result-source`    | `result_source`            |
| `--scenario`         | `context.scenario`         |
| `--method`           | `context.method`           |
| `--operating-regime` | `context.operating_regime` |
| `--fluid-id`         | `context.fluid_id`         |
| `--time-basis`       | `context.time_basis`       |

Use `--pretty` for human-readable output. Use `--json` for machine-readable output (default on non-TTY). Use `--verbose` to see which fields the flag layer touched.

Reading from stdin:

```bash
cat bundle.json | det validate --bundle -
```

### HTTP path

```http
POST /api/v1/validate HTTP/1.1
Authorization: Bearer det_…
Content-Type: application/json

<ValidationRequest JSON body>
```

Body cap: **per plan**, 2 MiB on Free, 4 MiB on Team, 10 MiB on Scale. Larger bodies return `413 payload_too_large` before JSON parsing. Each evidence item's `value`, serialized as JSON, is also limited to **1 MiB** on every plan; an item over it returns `400 invalid_request` at `evidence.N.value` with a message starting `inline value exceeds 1048576 bytes`.

Optional: supply `X-Correlation-Id` to track the request in logs.

### MCP path

```jsonc
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "validate",
    "arguments": {
      "version": "0.1",
      "domain": "fluid-simulation",
      "mode": "instant",
      "context": { ... },
      "evidence": [ ... ],
      "claims": [ ... ]
    }
  }
}
```

The MCP surface shares the same `ValidationRequestSchema` as HTTP. Note: `userCheckOverrides` (camelCase) is silently dropped; use `user_check_overrides` (snake_case).

## State the problem

Most checks read only the results, so they cannot notice a run that solved the wrong problem. When the caller has a problem statement, `det-prepare-bundle` (State the problem next to the result) shows the extra request that compares the two.

## Parameter inference heuristics

If the bundle is missing fields, infer them from available context and declare provenance for each inferred value.

The native solver formats in the table reach a bundle only as an extract from the `deterministic-extract` reducer included in `det` (`det-extract`; needs `uv`, and the first use of a format downloads its readers); a caller who already has CSV, JSON or Parquet evidence tables uses those instead.

| Signal                                                                                       | Inferred field                                                                |
| -------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| OpenFOAM (`.foam`), EnSight, CGNS, Fluent CFF (`.cas.h5`/`.dat.h5`)                          | `domain` = `fluid-simulation`                                                 |
| `.frd`, `.rst`/`.rth` with temperature results (thermal solve)                               | `domain` = `thermal-simulation`                                               |
| `.frd`, `.rst`/`.rth` with stress or mode results (static/modal solve)                       | `domain` = `structural-simulation`                                            |
| `.op2`/`.f06`                                                                                | `domain` = `structural-simulation`                                            |
| `.vtk`/`.vtu`                                                                                | any supported `domain`, decided by the solver/result context                  |
| A bare `.dat` (CalculiX `.dat` is content-detected; the suffix is shared by unrelated files) | never determines `domain`; if the context does not resolve it, ask the caller |
| `steadyState` time scheme, `simple` solver                                                   | `context.time_basis` = `steady`                                               |
| `pimple`, `piso` solver                                                                      | `context.time_basis` = `transient`                                            |
| `fvSolution`, `blockMesh`                                                                    | `context.method` = `FVM`                                                      |

For a fluid bundle, ask the caller to confirm `context.operating_regime`: `internal_pipe_flow` (inside pipes, ducts and closed channels), `external_aerodynamics` (subsonic air around a body) or `atmospheric_water_flow` (open-channel water). Laminar or turbulent is not a flow type. Any other name, or one you inferred, holds the result (`escalate`). Details: `det-prepare-bundle` (Flow type for fluid bundles).

## `context_provenance` — admitted paths

Declare provenance for any field value you inferred rather than reading directly. Use `tag: "llm_inferred"` for derived values, `tag: "llm_normalized"` for caller-stated values you canonicalized.

**Admitted paths** (any other path returns `400 invalid_context_provenance_path`):

- `context.method`
- `context.operating_regime`
- `context.scenario`
- `context.time_basis`
- `context.parameters.dynamic_viscosity`
- `context.parameters.kinematic_viscosity`
- `context.parameters.density`

**Not admitted:** `context.fluid_id`, `context.result_source`, `context.claimed_units.*`.

Inferred provenance can only lower or cap confidence — it never raises a verdict. When an `llm_inferred` or `llm_normalized` path lands on a verdict-affecting field, the engine caps the overall verdict at `uncertain` with reason `llm_parameter_dependency`.

**Acceptance limits declare it in their own value**, not here. In `user_check_overrides`, send `{ "value": 80000000, "origin": "ai_model" }` in place of the number when you chose or estimated the limit. Never send `person` or `document` unless a person or a named document gave you the value. The check cannot pass or fail on a limit declared `ai_model`. Details: `det-prepare-bundle` (Limits: never invent one) and https://deterministic.sh/docs/concepts/report-format/#who-chose-the-limit.

## Output interpretation

### Verdict (`report.summary.overall_status`)

| Status      | Meaning                                                                                                                                                                                                                                                                                                                                                     | Recommended action                                                                                                              |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `pass`      | All run checks satisfied the claims, and every check that did not run was silent (nothing sent, not turned on, or not applicable).                                                                                                                                                                                                                          | Accept the result. Record the `reportId`.                                                                                       |
| `fail`      | One or more checks found the evidence does not satisfy the claims.                                                                                                                                                                                                                                                                                          | Review failing `checks[]` entries. Fix the simulation or re-examine the claims.                                                 |
| `uncertain` | Checks ran but could not reach a deterministic verdict (e.g. LLM-inferred parameter dependency, phase ambiguity), or a check passed while another could not run on the data sent (a `not_run` such as `missing_required_field` or `missing_parameter`). The recommendation is `escalate`, and a check that could not run is named in `escalation_triggers`. | Review `checks[].uncertain_reason` and `not_run_reason`. Provide explicit parameters or the missing data to remove uncertainty. |
| `not_run`   | No checks ran (missing evidence, unsupported domain, etc.).                                                                                                                                                                                                                                                                                                 | Check `coverage[].not_run` for reasons. Ensure evidence items are properly shaped.                                              |

### Per-check `status` values

- `pass` — check ran and evidence satisfies the claim.
- `fail` — check ran, evidence does not satisfy the claim.
- `uncertain` — ran, could not reach a deterministic verdict.
- `not_run` — skipped; see `not_run_reason`.
- `timeout` — check exceeded its time budget (`timeout_reason`: `handler_budget_exceeded` or `dispatcher_guard_exceeded`). Counts toward `summary.timeouts`. Treated as `uncertain` for claim derivation.

## Error handling

### CLI exit codes

| Code | Meaning                                                                           | Action                                                           |
| ---- | --------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| `0`  | Report received, recommendation `accept`.                                         | Proceed.                                                         |
| `1`  | Report received, recommendation `escalate` or `reject`.                           | Investigate failing checks.                                      |
| `2`  | Caller error — HTTP 4xx, preflight failure, bundle load failure, missing API key. | Fix the bundle or credentials before retrying.                   |
| `3`  | Server error — HTTP 5xx.                                                          | Wait and retry once. If persistent, report with `correlationId`. |
| `4`  | Local IO / network failure — no HTTP response.                                    | Check network connectivity and host URL.                         |
| `64` | Internal CLI bug — uncaught exception.                                            | Report the full output.                                          |

### HTTP status codes

| Status                  | Code                         | Action                                                                                                                                                                                                                                                                         |
| ----------------------- | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `200`                   | —                            | Parse `report`.                                                                                                                                                                                                                                                                |
| `400 invalid_request`   | —                            | Fix `fieldErrors`. Check `invalid_context_provenance_path` / `invalid_context_provenance_conflict` for provenance issues. At `evidence.N.value` (`inline value exceeds 1048576 bytes`): reduce that table with `det-extract` (splitting one table across items does not help). |
| `401`                   | —                            | Set or refresh the API key.                                                                                                                                                                                                                                                    |
| `413 payload_too_large` | —                            | Bundle exceeds the plan's body cap. Reduce the evidence with `det-extract` (staged uploads are not currently available).                                                                                                                                                       |
| `422 invalid_request`   | `artifact_resolution_failed` | The artifact URI was not found. Staged uploads are not currently available, so every `r2-artifact://` reference fails; send the evidence inline.                                                                                                                               |
| `422 invalid_request`   | `declared_format_mismatch`   | The declared `format` does not match the artifact's byte signature. Omit `format` to let the engine detect it, or re-upload with the correct label.                                                                                                                            |
| `422 invalid_request`   | `invalid_limit_origin`       | A limit's origin declaration is malformed, or is on a parameter that is not an acceptance limit. Fix what the message names. Do not change the `origin` to one that is not true.                                                                                               |
| `500 internal`          | —                            | Retry once. Use `correlationId` to report the incident.                                                                                                                                                                                                                        |

### MCP JSON-RPC errors

| Code     | Name             | Action                                                                                                                                                                                   |
| -------- | ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `-32600` | `InvalidRequest` | Missing `validate` scope. Re-authorize with the `validate` scope.                                                                                                                        |
| `-32602` | `InvalidParams`  | Arguments exceed the plan's body cap or fail `ValidationRequestSchema` (including an item over the 1 MiB inline limit at `evidence.N.value`). Fix `structuredContent.error.fieldErrors`. |
| `-32603` | `InternalError`  | Repository failure after service completion. Use `data.correlationId` to report.                                                                                                         |

Service-level failures (the engine ran but the submission was invalid) return a `CallToolResult` with `isError: true` and `structuredContent.error`, not a JSON-RPC protocol error.

## Examples

### Example 1 — CLI, bundle file with flag overrides

```bash
export DETERMINISTIC_API_KEY=det_…

det validate \
  --bundle ./pipe_bundle.json \
  --operating-regime internal_pipe_flow \
  --time-basis steady \
  --pretty
```

Exit code `0` on accept, `1` on escalate/reject. A bundle that names a
`review_profile` exits `0` only when `report.profile_reading` is `accepted` (`det`
0.0.1-alpha.12 and later; earlier versions exit `0` on any `accept`, so read the field).

### Example 2 — HTTP, inline evidence

```bash
curl -s -X POST https://deterministic.sh/api/v1/validate \
  -H "Content-Type: application/json" \
  -d '{
    "version": "0.1",
    "domain": "fluid-simulation",
    "mode": "instant",
    "context": {
      "scenario": "pipe-re1000",
      "method": "FVM",
      "operating_regime": "internal_pipe_flow",
      "time_basis": "steady",
      "fluid_id": "water_liquid",
      "claimed_units": { "length": "m", "velocity": "m/s" }
    },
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
  }' \
  -K - <<CURLCFG | jq '.report.summary'
header = "Authorization: Bearer $DETERMINISTIC_API_KEY"
CURLCFG
```

### Example 3 — MCP tool call inside a Claude conversation

```jsonc
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "validate",
    "arguments": {
      "version": "0.1",
      "domain": "fluid-simulation",
      "mode": "instant",
      "context": {
        "scenario": "pipe-re12000",
        "method": "FVM",
        "operating_regime": "internal_pipe_flow",
        "time_basis": "steady",
        "claimed_units": { "length": "m", "velocity": "m/s" }
      },
      "context_provenance": [
        { "path": "context.operating_regime", "tag": "llm_inferred" },
        { "path": "context.time_basis", "tag": "llm_inferred" }
      ],
      "evidence": [
        {
          "id": "axial_profile",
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
          "subject": "axial_profile.u",
          "expectation": "axial velocity stays within the bounds for pipe flow"
        }
      ]
    }
  }
}
```

The flow type here was inferred, so the result is held (`escalate`) even though the checks pass. Have the caller confirm it and drop that entry.

On success, read the verdict from `result.structuredContent.report.summary.overall_status`. The `reportId` in `result.structuredContent.reportId` is the persistent audit reference.
