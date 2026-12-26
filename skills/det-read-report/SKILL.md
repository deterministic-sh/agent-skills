---
name: det-read-report
description: >-
  Fetch a previously persisted Deterministic validation report by ID and
  present a structured summary of its status, per-check breakdown, and
  domain-specific findings. Use when an agent needs to check the result of an
  earlier validation run, retrieve a report by a known ID, or surface check
  failures to a downstream process. Do NOT use to interpret or
  decide on the results — use det-interpret-results for that. Do NOT use when
  you do not yet have a report ID — run det-validate to create a report, or
  det-list-reports to find a past one.
---

# det-read-report

Fetch a Deterministic validation report by ID and present its overall status, per-check results, and failure details.

## When to use

**Use when:**

- You have a `reportId` from a previous `det validate` run or MCP `validate` call and need the full result.
- A downstream step requires the pass/fail/uncertain verdict before proceeding.
- You want to surface which checks failed and their status.
- A person asks for the report as a file to keep or send: see [Save as a file](#save-as-a-file).

**Do not use when:**

- You do not yet have a `reportId` — call `det-validate` to create a report, or `det-list-reports` to find a past one.
- You want to decide what to do about the results — use `det-interpret-results` for that.

## Prerequisites

- A valid `reportId` (UUID v4). Obtained from a prior `det validate` / MCP `validate` response, or from `det-list-reports`.
- An API credential with at least the `validate` scope (covers `validate`, `read-report` and `list-reports`).

## Transport selection

Three equivalent transports are available. Choose based on your runtime context.

| Transport | When to use                                                                                                       |
| --------- | ----------------------------------------------------------------------------------------------------------------- |
| CLI       | Interactive terminal use, shell scripts, CI pipelines where `det` is installed                                    |
| HTTP      | Any language that can issue HTTP requests; works when the CLI is not available                                    |
| MCP       | Running inside an MCP host (Claude desktop, VS Code Copilot, ChatGPT) with an active Deterministic MCP connection |

All three return the same `ReportResponse` payload.

## Steps

### CLI

```bash
# Pretty (default on TTY)
det get report <reportId>

# Machine-readable JSON (default on non-TTY; explicit flag on TTY)
det get report <reportId> --json

# Target a specific host
det get report <reportId> --host https://api.yourdomain.com
```

Auth: reads `DETERMINISTIC_API_KEY` from the environment, or the stored credentials from `det auth login`.

Exit codes: `0` = report fetched (check verdict for pass/fail), `2` = 4xx (bad ID, not found, no auth), `3` = 5xx.

#### Save as a file

When a person asks for the report as a file to keep or send, save it as Markdown or PDF:

```bash
# Writes deterministic-report-<reportId>.md in the current folder
det get report <reportId> --format markdown

# A PDF under a chosen name
det get report <reportId> --format pdf --out review.pdf
```

The file is written to disk and never printed to the terminal; stdout is empty and stderr has one `Wrote <file> (<n> bytes).` line. `det` never replaces an existing file unless you add `--force`. Tell the person where the file is. Do not read the file to reason over the report: the JSON from `det get report <reportId> --json` remains the form to read. A PDF of a very large report is refused (exit `2`); save it with `--format markdown` instead. If `det` reports an unknown flag `--format`, the installed `det` is older than this feature; use `GET /api/v1/reports/<reportId>/summary?format=markdown` (or `pdf`), documented at https://deterministic.sh/docs/api/reports-summary/.

### HTTP

```http
GET /api/v1/reports/<reportId> HTTP/1.1
Authorization: Bearer det_…
```

Optional: `X-Correlation-Id: <your-id>` — echoed in the response header for log correlation.

### MCP

```jsonc
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "read-report",
    "arguments": { "reportId": "5f1c6e9e-1e0a-4f84-9a1e-a14b60bb3f6a" }
  }
}
```

Required scope: `validate` (same scope that covers the `validate` tool).

On success, `structuredContent` contains the full `ReportResponse`.

## Output interpretation

A successful response has this shape (CLI `--json`, HTTP 200 / MCP `isError: false`). The report itself is under `report`; the fields beside it describe the stored record:

```jsonc
{
  "reportId": "5f1c6e9e-1e0a-4f84-9a1e-a14b60bb3f6a",
  "correlationId": "5fb1…",
  "domain": "fluid-simulation",
  "createdAt": "2026-05-08T12:00:00.000Z",
  "status": "success",
  "overallStatus": "fail",
  "report": {
    "summary": {
      "total_checks": 21,
      "overall_status": "fail",      // "pass" | "fail" | "uncertain"
      "definitive_passes": 4,
      "definitive_failures": 2,
      "uncertain": 2,
      "not_run": 13,
      "timeouts": 0
    },
    "recommendation": {
      "action": "reject",            // "accept" | "escalate" | "reject"
      "reason": "2 check(s) failed",
      "escalation_triggers": ["convergence.residual_trend", "range.regime_specific_bounds"]
    },
    "checks": [
      {
        "id": "range.regime_specific_bounds",
        "category": "plausibility",
        "severity": "high",
        "status": "fail",
        "evidence": "1 regime-bound violation(s): u_ms: row 4 value 71.1 outside [-50, 50] for internal_pipe_flow velocity"
      },
      {
        "id": "conservation.mass_over_time",
        "category": "conservation",
        "severity": "high",
        "status": "not_run",
        "not_run_reason": "not_applicable",
        "evidence": "no field maps to mass_flow_rate or mass role"
      }
      // …
    ],
    "claims": [ /* claim-level verdicts */ ]
  }
}
```

`det validate --json` prints the same `report` object under `report`, beside `reportId` and `correlationId`. Read `report.summary` and `report.recommendation`, never top-level `summary` or `recommendation`: they do not exist.

**Overall status meanings:**

| `report.summary.overall_status` | `report.recommendation.action` | Meaning                                                                                                                |
| ------------------------------- | ------------------------------ | ---------------------------------------------------------------------------------------------------------------------- |
| `pass`                          | `accept`                       | Every check that ran passed and every check that did not run was silent; report is consistent with claimed parameters  |
| `fail`                          | `reject`                       | One or more checks failed; do not treat results as validated                                                           |
| `uncertain`                     | `escalate`                     | Checks ran but could not reach a definitive verdict, or a check could not run on the data sent; human review warranted |
| `not_run`                       | `escalate`                     | No check ran; nothing was validated                                                                                    |

**Say how much ran.** `accept` means the checks that could run passed, not that every check ran. A bundle with one evidence table often runs a handful of a domain's checks. When reporting an outcome, give the counts from `report.summary` (for example "4 of 22 checks ran and passed; 18 did not run") and the `not_run_reason` values of the rest, so the reader can tell an `accept` over 4 checks from one over 20.

`overall_status: pass` means every check that did not run was silent (`missing_required_artifact`, `not_configured`, `not_applicable`). A `not_run` with any other reason, such as `missing_required_field`, `missing_parameter`, `invalid_parameter` or `degenerate_evidence`, beside a `pass` makes `overall_status` and its claim `uncertain`. Such a check also routes the recommendation to `escalate` and is named in `escalation_triggers`, so the two fields always agree: `accept` only with `pass`, `reject` only with `fail`, `escalate` with `uncertain` or `not_run`.

**Per-check `status` values:**

| Value       | Meaning                                                                     |
| ----------- | --------------------------------------------------------------------------- |
| `pass`      | Check succeeded                                                             |
| `fail`      | Check detected an inconsistency or violation                                |
| `uncertain` | Check ran but could not determine a verdict (e.g. insufficient evidence)    |
| `not_run`   | Check did not run; `not_run_reason` says whether it was skipped or blocked  |
| `timeout`   | Check exceeded its time budget; treated as `uncertain` for claim derivation |

When reporting results, list `fail` checks first, then `uncertain`, then `timeout`.

## Error handling

Both HTTP and MCP use a unified 404 — there is no distinction between a report that does not exist and one that belongs to a different actor. This prevents information leakage.

| Condition                                    | HTTP                              | MCP                                                                                      |
| -------------------------------------------- | --------------------------------- | ---------------------------------------------------------------------------------------- |
| Report not found or belongs to another actor | `404 report_not_found`            | `isError: true`, `structuredContent.error.code = "not_found"`                            |
| Invalid or missing API key                   | `401 unauthorized` (plain text)   | `isError: true`, code `-32600 InvalidRequest`                                            |
| `reportId` not a valid UUID                  | `400` or `422`                    | `isError: true`, code `-32602 InvalidParams`                                             |
| Repository failure                           | `500 internal` (message redacted) | `isError: true`, code `-32603 InternalError`; `data.correlationId` available for support |

On a `not_found` error, verify:

1. The `reportId` is copied exactly — no truncation, no extra whitespace.
2. The credential matches the one used when the report was created (reports are actor-scoped).
3. The report was not submitted to a different environment (production vs. preview host).

## Supported domains

<!-- domains-inventory:start -->

Supported `domain` values (canonical kebab-case ids). The snake_case alias is accepted wherever a domain is written or read (`validate`, the `list-checks` / `describe-domain` catalog tools, the `GET /api/v1/reports?domain=` filter and both feedback-candidate filters) and canonicalized before it is stored or compared, so stored reports and feedback aggregates carry the canonical id and an alias filter returns the same rows as the canonical one. Generated from the engine check inventory by `npm run generate:agent-surfaces`; do not edit between the markers.

| Domain                  | Alias                   | Checks | Reference                                         |
| ----------------------- | ----------------------- | ------ | ------------------------------------------------- |
| `fluid-simulation`      | `fluid_simulation`      | 21     | https://deterministic.sh/docs/domains/cfd/        |
| `structural-simulation` | `structural_simulation` | 22     | https://deterministic.sh/docs/domains/structural/ |
| `thermal-simulation`    | `thermal_simulation`    | 16     | https://deterministic.sh/docs/domains/thermal/    |

<!-- domains-inventory:end -->

## Examples

### Example 1 — CLI fetch, TTY pretty output

```bash
export DETERMINISTIC_API_KEY=det_…

det get report 5f1c6e9e-1e0a-4f84-9a1e-a14b60bb3f6a
```

Expected TTY output (abbreviated):

```
Report      5f1c6e9e-1e0a-4f84-9a1e-a14b60bb3f6a
Created     2026-05-08T12:00:00.000Z
Domain      fluid-simulation

Overall status fail

Validation report
  recommendation: reject — 2 check(s) failed
  summary: total=21 pass=4 fail=2 uncertain=2 not_run=13 overall=fail
  escalation: convergence.residual_trend, range.regime_specific_bounds

Checks
  - convergence.residual_trend: fail
    residuals not decreasing: slope=4.000e-4 (non-negative)
  - range.regime_specific_bounds: fail
    1 regime-bound violation(s): u_ms: row 4 value 71.1 outside [-50, 50] for internal_pipe_flow velocity
```

CLI exits `1` when `recommendation` is `reject` or `escalate`.

When the report carries `profile_completion`, the request named a review profile.
Treat the result as accepted only when `report.profile_reading` is `accepted`: the
recommendation can be `accept` while the profile is `incomplete`.

### Example 2 — HTTP fetch in a CI script

```bash
REPORT_ID="5f1c6e9e-1e0a-4f84-9a1e-a14b60bb3f6a"
RESPONSE=$(curl -sf \
  "https://api.yourdomain.com/api/v1/reports/${REPORT_ID}" \
  -K - <<CURLCFG
header = "Authorization: Bearer ${DETERMINISTIC_API_KEY}"
CURLCFG
)

STATUS=$(echo "$RESPONSE" | jq -r '.report.summary.overall_status')
echo "Validation status: $STATUS"

if [ "$STATUS" != "pass" ]; then
  echo "Failing checks:"
  echo "$RESPONSE" | jq -r '.report.checks[] | select(.status == "fail") | "  \(.id) — \(.evidence)"'
  exit 1
fi
```

### Example 3 — MCP tool call from an agent

```jsonc
// Request
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "read-report",
    "arguments": { "reportId": "a2b3c4d5-e6f7-8901-abcd-ef1234567890" }
  }
}

// Success response (abbreviated)
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "content": [{ "type": "text", "text": "report a2b3…: status=pass" }],
    "structuredContent": {
      "reportId": "a2b3c4d5-e6f7-8901-abcd-ef1234567890",
      "status": "success",
      "overallStatus": "pass",
      "report": {
        "summary": { "total_checks": 21, "overall_status": "pass", "definitive_passes": 6, "definitive_failures": 0, "uncertain": 0, "not_run": 15, "timeouts": 0 },
        "recommendation": { "action": "accept" },
        "checks": [ /* … */ ]
      }
    }
  }
}
```
