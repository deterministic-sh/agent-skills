---
name: det-list-reports
description: >-
  List historical validation reports with optional filters for domain, status,
  agent label, and date range, over the CLI, HTTP, or MCP. Use when an agent
  needs to retrieve a paginated list of past validation reports, filter reports
  by outcome (pass/fail/uncertain/not_run/errored), find the ID of a past
  report, or iterate through all reports for a given time window. Trigger
  phrases: "list reports", "show my reports", "find failed validations", "get
  reports for last week", "paginate through reports", "how many validations
  passed". Do NOT use when fetching a single report by a known ID — use
  det-read-report for that.
---

# det-list-reports

Retrieve a paginated, account-scoped list of historical validation reports.

## When to use

**Use when:**

- Listing past validation reports with optional filtering by domain, status, agent label, or date range.
- Finding the ID of a past report, to open it with `det-read-report`.
- Paginating through a large result set using cursor-based navigation.
- Finding out whether a validation whose response never arrived was stored (filter by its `agent_id`). A new report reaches this list a few seconds after it is stored, so if it is not there, wait a few seconds and list again before concluding it was not stored.

**Do not use when:**

- Fetching the full detail of a single known report — use `det-read-report`.
- Saving many reports to a file: use `det export reports --out <file.csv|file.jsonl>` with the same filters (`--content full` for complete reports, `--resume` after an interruption), documented at https://deterministic.sh/docs/cli/export-reports/. It needs 0.0.1-alpha.9 or later; if `det` reports an unknown command, use `GET /api/v1/reports/export`, documented at https://deterministic.sh/docs/api/reports-export/.
- You just validated and already hold the `reportId`. A new report appears in this list a few seconds after `validate` returns, while `det-read-report` opens it at once.

## Right after validate

The list is indexed a few seconds behind `validate`. If a report whose id `validate` returned is not in the list, it is not missing: open it by id with `det-read-report` (`det get report <id>`, `GET /api/v1/reports/:id` or the `read-report` tool), or wait a few seconds and list again.

## Transport selection

Three equivalent transports return the same `{ reports, nextCursor }` payload.

| Transport | When to use                                                                                                                                       |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| CLI       | Terminal use, shell scripts, CI. Needs `@deterministic-sh/cli` 0.0.1-alpha.8 or later; if `det` reports an unknown command, update it or use HTTP |
| HTTP      | Any language that can issue HTTP requests                                                                                                         |
| MCP       | Running inside an MCP host with an active Deterministic MCP connection: the `list-reports` tool                                                   |

## Prerequisites

- CLI and HTTP: an API key (keys start with `det_`) in `$DETERMINISTIC_API_KEY`, or for the CLI the credentials stored by `det auth login`.
- MCP: an OAuth token with the `validate` scope.
- The credential must belong to the account that owns the reports. Every report on that account is listed, whichever key or agent created it.

## CLI

```bash
det list reports --status fail --from 2026-05-01 --limit 50
det list reports --json --cursor "<nextCursor>"
```

Flags: `--domain`, `--status`, `--agent-id`, `--from`, `--to`, `--limit`, `--cursor`, `--host`, `--json`, `--pretty`. One page per call.

Exit codes: `0` = listed (an empty list included), `2` = invalid flag or 4xx, `3` = 5xx, `4` = network failure.

## MCP

```json
{ "name": "list-reports", "arguments": { "status": "fail", "from": "2026-05-01T00:00:00Z", "limit": 50 } }
```

Arguments have the names and meaning of the query parameters below. An unknown argument is refused. Refusals carry `structuredContent.error.code`: `invalid_request` with `details.reason`, or `rate_limited` with `details.retryAfterMs`.

## HTTP authentication

```http
Authorization: Bearer $DETERMINISTIC_API_KEY
```

No `Content-Type` header is needed for GET requests. Do not send a request body — a non-empty body is rejected with `400 invalid_request`.

## Supported domains

<!-- domains-inventory:start -->

Supported `domain` values (canonical kebab-case ids). The snake_case alias is accepted wherever a domain is written or read (`validate`, the `list-checks` / `describe-domain` catalog tools, the `GET /api/v1/reports?domain=` filter and both feedback-candidate filters) and canonicalized before it is stored or compared, so stored reports and feedback aggregates carry the canonical id and an alias filter returns the same rows as the canonical one. Generated from the engine check inventory by `npm run generate:agent-surfaces`; do not edit between the markers.

| Domain                  | Alias                   | Checks | Reference                                         |
| ----------------------- | ----------------------- | ------ | ------------------------------------------------- |
| `fluid-simulation`      | `fluid_simulation`      | 21     | https://deterministic.sh/docs/domains/cfd/        |
| `structural-simulation` | `structural_simulation` | 22     | https://deterministic.sh/docs/domains/structural/ |
| `thermal-simulation`    | `thermal_simulation`    | 16     | https://deterministic.sh/docs/domains/thermal/    |

<!-- domains-inventory:end -->

## Endpoint

```
GET https://deterministic.sh/api/v1/reports
```

### Query parameters

| Parameter  | Type               | Required | Notes                                                                                                                                                             |
| ---------- | ------------------ | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `domain`   | string             | no       | Exact match, e.g. `fluid-simulation`. Pattern: `[a-z0-9_-]+`, max 64 chars.                                                                                       |
| `status`   | string             | no       | One of `pass`, `fail`, `uncertain`, `not_run`, `errored`. `errored` covers service-failure rows; the other four mirror `ValidationReport.summary.overall_status`. |
| `agent_id` | string             | no       | Exact match on the `agent_id` label sent with the validate request. 1 to 128 characters, `[A-Za-z0-9_.:-]`.                                                       |
| `from`     | ISO-8601 timestamp | no       | Inclusive lower bound on `createdAt`.                                                                                                                             |
| `to`       | ISO-8601 timestamp | no       | Inclusive upper bound on `createdAt`. A bare date means midnight UTC at the start of that day.                                                                    |
| `cursor`   | string             | no       | Opaque cursor from a previous response's `nextCursor`. Do not parse or construct cursors manually.                                                                |
| `limit`    | integer            | no       | Page size. Default `20`. Min `1`, max `100`.                                                                                                                      |

Any validation failure on any parameter returns `400 invalid_request`. Per-field error detail is intentionally not exposed on this endpoint. The MCP tool names the cause in `details.reason`.

### Response shape

```jsonc
{
  "reports": [
    {
      "id": "8d4a…",
      "domain": "fluid-simulation",
      "agentId": "run-2026-05-22-0042",
      "status": "pass",
      "createdAt": "2026-05-22T18:13:09.000Z",
      "checkCounts": {
        "pass": 12,
        "fail": 0,
        "uncertain": 0,
        "not_run": 0,
        "timeout": 0,
        "errored": 0,
        "total": 12
      },
      "falseConfidenceRate": null
    }
  ],
  "nextCursor": "eyJ0Ijox…"
}
```

`nextCursor` is `null` when there are no more rows. When present, replay the same request with `?cursor=<nextCursor>` appended (keep all other parameters the same).

Rows are returned in `(createdAt DESC, id DESC)` order — newest first.

`falseConfidenceRate` is reserved and always `null` in the current API version.

## Rate limit

600 requests per minute per account, shared by the HTTP API, the CLI and the MCP `list-reports` tool. Rejections return `429 rate_limited` with a `Retry-After` header indicating the wait in seconds.

## Retention note

The listing endpoint reads from the `report_summary` projection. A daily sweep deletes each report, its listing entry and its stored contents together once it is past your current plan's retention window (30 days on Free, 12 months on Team, and for as long as you are subscribed on Scale, extended by up to 30 days after a plan change; when a paid plan ends or is downgraded, the previous, longer window stays in force for 90 days), so a report that has left this listing is no longer available from `GET /api/v1/reports/:id` either.

## HTTP error codes

| HTTP | Code              | Cause                                                                        |
| ---- | ----------------- | ---------------------------------------------------------------------------- |
| 400  | `invalid_request` | Any query-parameter validation failure, or non-empty GET body.               |
| 401  | `unauthorized`    | Missing or invalid API key, or an MCP OAuth token sent to the HTTP endpoint. |
| 429  | `rate_limited`    | Per-owner cap exceeded. Read `Retry-After`.                                  |
| 500  | `internal`        | Repository or database failure.                                              |

## Examples

### Example 1 — List the 20 most recent reports

```bash
curl -s \
  "https://deterministic.sh/api/v1/reports" \
  -K - <<CURLCFG | jq .
header = "Authorization: Bearer $DETERMINISTIC_API_KEY"
CURLCFG
```

### Example 2 — Filter failed reports in a date range, paginate

First page:

```bash
curl -s \
  "https://deterministic.sh/api/v1/reports?status=fail&from=2026-05-01T00:00:00Z&to=2026-05-31T23:59:59Z&limit=50" \
  -K - <<CURLCFG | jq .
header = "Authorization: Bearer $DETERMINISTIC_API_KEY"
CURLCFG
```

If the response includes `"nextCursor": "eyJ0Ijox…"`, fetch the next page:

```bash
curl -s \
  "https://deterministic.sh/api/v1/reports?status=fail&from=2026-05-01T00:00:00Z&to=2026-05-31T23:59:59Z&limit=50&cursor=eyJ0Ijox…" \
  -K - <<CURLCFG | jq .
header = "Authorization: Bearer $DETERMINISTIC_API_KEY"
CURLCFG
```

Continue until `nextCursor` is `null`.

### Example 3 — List all errored validations for a specific domain

```bash
curl -s \
  "https://deterministic.sh/api/v1/reports?domain=fluid-simulation&status=errored" \
  -K - <<CURLCFG | jq '.reports[] | {id, createdAt}'
header = "Authorization: Bearer $DETERMINISTIC_API_KEY"
CURLCFG
```
