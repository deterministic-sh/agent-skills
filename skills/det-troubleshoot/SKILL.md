---
name: det-troubleshoot
description: >-
  Diagnose and resolve errors from Deterministic CLI commands, HTTP API calls,
  and MCP tool invocations. Use when a det command fails, an HTTP request
  returns an error, an MCP tool call returns isError: true, or the agent needs
  to understand an exit code, HTTP status, or JSON-RPC error code. Trigger
  phrases: "error", "failing", "not working", "what went wrong", "debug",
  "401", "429", "exit code 2", "invalid_request", "rate limited", "unauthorized",
  "report not found", "payload too large", "why did this fail". Do NOT use for
  first-time credential setup — use det-onboard instead.
---

# det-troubleshoot

Diagnose common errors from the Deterministic CLI, HTTP API, and MCP transport, and identify the correct remediation for each.

## When to use

**Use when:**

- A `det` CLI command exited with a non-zero code and you need to understand why.
- An HTTP API call returned a non-200 status and you need to parse the error envelope.
- An MCP tool call returned `isError: true` and you need to identify the cause.
- You need to handle rate limiting or back off correctly.

**Do not use when:**

- No credentials are configured yet — use det-onboard.
- The error is in bundle construction — use det-prepare-bundle for schema guidance.

## Transports covered

CLI, HTTP, and MCP.

---

## CLI exit codes

| Code | Meaning                                                                                                                                                                  | Common causes                                                                                                                |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| `0`  | Report received; `recommendation.action = accept`, and any named review profile is complete. Also: auth signup/login/logout/whoami success.                              | —                                                                                                                            |
| `1`  | Report received; `recommendation.action = escalate` or `reject`, or a named review profile is incomplete or not applicable (`report.profile_reading` is not `accepted`). | The validation ran; the simulation evidence did not pass. Review the report.                                                 |
| `2`  | Caller error — the request was not sent or was rejected before processing.                                                                                               | HTTP 4xx response, preflight failure, bundle load failure, missing or invalid API key, credentials file error, invalid host. |
| `3`  | Server error — HTTP 5xx.                                                                                                                                                 | Transient Deterministic service failure. Retry with back-off.                                                                |
| `4`  | Local IO or network failure — fetch threw; no HTTP response received.                                                                                                    | No internet, DNS failure, wrong host URL, firewall.                                                                          |
| `64` | Internal CLI bug — uncaught exception.                                                                                                                                   | Report this as a bug with the full stderr output.                                                                            |

The review-profile part of codes `0` and `1` starts in `det` 0.0.1-alpha.12. Earlier versions exit `0` on any `accept`, so check `report.profile_reading` there.

**First check after any non-zero exit:** read stderr. The CLI writes a human-readable error line to stderr on exit codes 2, 3, and 4.

---

## Supported domains

<!-- domains-inventory:start -->

Supported `domain` values (canonical kebab-case ids). The snake_case alias is accepted wherever a domain is written or read (`validate`, the `list-checks` / `describe-domain` catalog tools, the `GET /api/v1/reports?domain=` filter and both feedback-candidate filters) and canonicalized before it is stored or compared, so stored reports and feedback aggregates carry the canonical id and an alias filter returns the same rows as the canonical one. Generated from the engine check inventory by `npm run generate:agent-surfaces`; do not edit between the markers.

| Domain                  | Alias                   | Checks | Reference                                         |
| ----------------------- | ----------------------- | ------ | ------------------------------------------------- |
| `fluid-simulation`      | `fluid_simulation`      | 22     | https://deterministic.sh/docs/domains/cfd/        |
| `structural-simulation` | `structural_simulation` | 22     | https://deterministic.sh/docs/domains/structural/ |
| `thermal-simulation`    | `thermal_simulation`    | 18     | https://deterministic.sh/docs/domains/thermal/    |

<!-- domains-inventory:end -->

## HTTP error codes

All error responses use a shared envelope:

```jsonc
{
  "error": {
    "code": "...",
    "message": "...",
    "fieldErrors": [ /* present for schema failures */ ],
    "details": { /* present for some codes */ },
    "correlationId": "...",  /* present for 500 */
    "artifactId": "..."      /* present for artifact resolution failures */
  }
}
```

### 400 `invalid_request`

Schema or semantic validation failure. Check `error.fieldErrors` for the list of offending fields:

```jsonc
{
  "error": {
    "code": "invalid_request",
    "message": "Request does not match schema",
    "fieldErrors": [
      { "path": "evidence.0.schema", "message": "Required" }
    ]
  }
}
```

Common `fieldErrors` causes:

| `fieldErrors[].path`             | Likely fix                                                                                                                                                                                                               |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `evidence.<n>.schema`            | The `schema` field is required on every evidence item.                                                                                                                                                                   |
| `domain`                         | Use a canonical kebab-case id from Supported domains (e.g. `fluid-simulation`); the snake_case alias is accepted and canonicalized.                                                                                      |
| `mode`                           | Use `instant` or `flag`. `gate` is reserved and rejected at service time.                                                                                                                                                |
| `user_check_overrides.__proto__` | The keys `__proto__`, `prototype`, and `constructor` are forbidden at every nesting level.                                                                                                                               |
| `context_provenance.<n>.path`    | The path is not in the admitted set. Only `context.method`, `context.operating_regime`, `context.scenario`, `context.time_basis`, and `context.parameters.{dynamic_viscosity,kinematic_viscosity,density}` are accepted. |

For the `GET /api/v1/reports` endpoint, parameter validation errors do not include per-field detail. Re-check all query parameters against the allowed types and ranges (see det-list-reports).

### 401 `unauthorized`

Plain-text `unauthorized` body (no JSON envelope). Causes:

1. `Authorization` header is missing — add `Authorization: Bearer $DETERMINISTIC_API_KEY`.
2. The API key is expired or revoked — generate a new key in the dashboard.
3. The API key format is wrong — keys start with `det_` followed by a random string (no `live`/`test` segment, no key id).
4. MCP-source actor on an HTTP-only endpoint — MCP OAuth tokens do not work against the HTTP API endpoints and vice versa.

Verify with `det auth whoami` (CLI) or by checking whether `$DETERMINISTIC_API_KEY` is set in the environment.

### 413 `payload_too_large`

```jsonc
{
  "error": {
    "code": "payload_too_large",
    "message": "Request body exceeds 2097152 bytes",
    "details": { "reason": "request_body" }
  }
}
```

The `POST /api/v1/validate` body cap is **per plan**: 2 MiB on Free, 4 MiB on Team, 10 MiB on Scale (the `message` reports the caller's cap). If evidence pushes the bundle over that limit:

1. Reduce the evidence with `det-extract` (coarser surface, fewer fields, a probe line), or drop evidence items the checks do not need.
2. Re-submit the bundle once it fits.

Staged uploads (`det-stage-artifact`, `POST /api/artifacts/staging`) are not currently available: the endpoint answers `404` on every plan, so they are not a way around the cap.

### 400 `invalid_request` at `evidence.N.value`

```jsonc
{ "path": "evidence.0.value", "message": "inline value exceeds 1048576 bytes (got 1500002). One inline evidence item is limited to 1 MiB on every plan; reduce the table (fewer rows, columns or digits). Splitting one table across items does not help: items are not recombined." }
```

One evidence item's `value`, serialized as JSON, is over the inline limit: 1 MiB (1,048,576 bytes) on every plan, whatever the plan's body cap. Reduce that table with `det-extract` (fewer rows, fewer columns, fewer digits) until it fits. Splitting it across several evidence items does not help: items are not recombined, a check reads one table per role, and the other pieces would be accepted but left unchecked.

### 429 `rate_limited`

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 12
```

Read the `Retry-After` response header (value is seconds until the next window boundary). Wait that many seconds before retrying. Do not retry immediately — the fixed-window counter will still reject the request.

Rate limits:

- `POST /api/v1/validate` and `GET /api/v1/reports/:id`: 100 requests per minute per API key (enforced by Better Auth).
- `GET /api/v1/reports` (listing): 600 requests per minute per owner across all auth modes.
- `POST /api/artifacts/staging`: not currently available (answers `404`).

### 500 `internal`

```jsonc
{
  "error": {
    "code": "internal",
    "message": "internal error",
    "correlationId": "5fb1…"
  }
}
```

Transient service failure. The `correlationId` is the pivot for support escalation. Retry with exponential back-off. If the error persists, report it with the `correlationId`.

---

## MCP JSON-RPC error codes

MCP errors surface as a `CallToolResult` with `isError: true`, not as a top-level JSON-RPC `error` frame (except for raw HTTP body cap rejections which return HTTP `413` before JSON-RPC parsing).

### Structured error shape

For `validate` tool schema failures, a `structuredContent.error` envelope is also present alongside `content[0].text`:

```jsonc
{
  "isError": true,
  "content": [{ "type": "text", "text": "Request does not match schema" }],
  "structuredContent": {
    "error": {
      "code": "invalid_request",
      "message": "Request does not match schema",
      "fieldErrors": [{ "path": "evidence.0.schema", "message": "Required" }]
    }
  }
}
```

For scope failures and internal errors, only `content[0].text` is set.

### Error code table

| JSON-RPC code | Name                                    | When                                                                                                                                                                                                                                                                                                                                                                                                                             |
| ------------- | --------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `-32600`      | `InvalidRequest`                        | Missing required OAuth scope. `validate` and `read-report` require the `validate` scope; `submit-feedback` requires `feedback:write`; `list-feedback-candidates` requires `feedback:read`; `create_requirement_set`, `create_requirement_draft` and `discard_requirement_draft` require `requirements:write`; `list_requirement_sets`, `list_requirement_revisions` and `read_requirement_revision` require `requirements:read`. |
| `-32602`      | `InvalidParams`                         | Tool arguments exceed the plan's body cap, or the `validate` arguments do not match `ValidationRequestSchema` (including an evidence item over the 1 MiB inline limit, at `evidence.N.value`). Check `structuredContent.error.fieldErrors`.                                                                                                                                                                                      |
| `-32001`      | `report_not_found`                      | The `reportId` does not exist or belongs to a different account (unified-404).                                                                                                                                                                                                                                                                                                                                                   |
| `-32002`      | `idempotency_conflict_payload_mismatch` | The same `idempotencyKey` was submitted before with a different payload. Use a new `idempotencyKey` for a different feedback event.                                                                                                                                                                                                                                                                                              |
| `-32603`      | `InternalError`                         | Repository or service failure. `data.correlationId` carries the pivot id for support escalation.                                                                                                                                                                                                                                                                                                                                 |

---

## Common bundle errors

### `fieldErrors` parsing

The `fieldErrors` array uses dot-joined paths. An index in a path (`evidence.0.schema`) refers to the element at that position in the array. For `user_check_overrides`, the check ID itself contains a literal dot — split from the right or use `message` to disambiguate:

```jsonc
{ "path": "user_check_overrides.fluid-sim.eos.eos_tolerance", "message": "..." }
// check ID = "fluid-sim.eos", key = "eos_tolerance"
```

### Missing required fields

Every evidence item requires at minimum: `id`, `kind`, `role`, `format`, and either `value` (inline) or `uri` (artifact reference). Missing any of these produces a `fieldErrors` entry.

### Unknown domain or mode

- `domain`: must be one of the supported domains (see Supported domains); a well-formed but unknown value is the service-time `422` with `details.domain`.
- `mode`: `instant` and `flag` are accepted. `gate` parses but is rejected at service time.

### Limit origin refused (`422 invalid_request`, `details.ingestionCode: "invalid_limit_origin"`)

A limit in `user_check_overrides` can be a number or `{ "value", "origin", "reference"? }`. The request is refused before any check runs when the object is malformed. `details.field` and the message say where and why. Over MCP the code is at `structuredContent.error.cause.code`.

- `origin` must be `person`, `document` or `ai_model`. `not_declared` is only for reports: to leave the origin out, send the plain number.
- `value` must be a finite number, not a string.
- `reference` is accepted only with `document`: 1 to 200 characters, not blank.
- Only acceptance limits take an origin: `allowable_stress_pa`, `displacement_fraction_limit`, `required_load_factor`, `damage_limit` and `temperature_limit_k`, each on its own check. Check the spelling of the check id and the parameter.

Keep the origin true when you fix it: `ai_model` when an agent chose the value. A `pass` or `fail` that rests on a limit declared `ai_model` becomes `uncertain` with `llm_parameter_dependency`. That is the intended result, not an error. Details: https://deterministic.sh/docs/concepts/report-format/#who-chose-the-limit.

### Artifact not found (`422 artifact_resolution_failed`)

The `r2-artifact://` URI referenced in an evidence item could not be resolved. Staged uploads are not currently available on any plan, so every `r2-artifact://` reference fails this way today. Send the evidence inline in `value` instead, reduced with `det-extract` if an item is over the 1 MiB inline limit.

---

## Auth failure checklist

Run through this list in order:

1. `[ -n "$DETERMINISTIC_API_KEY" ] && echo "set" || echo "not set"` — is the variable set? Never print the full key.
2. `det auth whoami` — does it print a host and key without error?
3. Check the key format: does it start with `det_`?
4. Verify the host: `det auth whoami` shows the active host. Confirm it matches where you expect to send requests.
5. Check for `http://` with a non-loopback host: the CLI rejects this. Use `https://` for all non-localhost targets.
6. If using MCP: confirm your OAuth token has the `validate` scope by checking the `WWW-Authenticate` challenge or the OAuth discovery endpoint (`/.well-known/oauth-protected-resource`).

---

## Examples

### Example 1 — Decode a CLI exit code 2

```bash
det validate --bundle bundle.json
# exit code: 2
# stderr: Error: missing API key
```

Fix:

```bash
export DETERMINISTIC_API_KEY=det_…
det validate --bundle bundle.json
```

### Example 2 — Handle a 429 rate limit in a shell loop

```bash
while true; do
  response=$(curl -s -w "\n%{http_code}" \
    -H "Content-Type: application/json" \
    -d @bundle.json \
    "https://deterministic.sh/api/v1/validate" \
    -K - <<CURLCFG
header = "Authorization: Bearer $DETERMINISTIC_API_KEY"
CURLCFG
  )
  http_code=$(echo "$response" | tail -1)
  body=$(echo "$response" | head -n -1)

  if [ "$http_code" = "429" ]; then
    retry_after=$(curl -sI \
      "https://deterministic.sh/api/v1/validate" \
      -K - <<CURLCFG | \
      grep -i 'retry-after' | awk '{print $2}' | tr -d '\r'
header = "Authorization: Bearer $DETERMINISTIC_API_KEY"
CURLCFG
    )
    echo "Rate limited. Waiting ${retry_after}s..."
    sleep "$retry_after"
  else
    echo "$body"
    break
  fi
done
```

### Example 3 — Parse fieldErrors from a 400 response

```bash
curl -s \
  -H "Content-Type: application/json" \
  -d @bad-bundle.json \
  "https://deterministic.sh/api/v1/validate" \
  -K - <<CURLCFG | \
  jq '.error.fieldErrors[] | "\(.path): \(.message)"'
header = "Authorization: Bearer $DETERMINISTIC_API_KEY"
CURLCFG
```

Output:

```
"evidence.0.schema: Required"
"domain must be 1–64 characters of [a-z0-9_-]"
```

Fix the bundle fields indicated by each `path`, then resubmit.
