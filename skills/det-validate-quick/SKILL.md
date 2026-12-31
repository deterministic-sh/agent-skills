---
name: det-validate-quick
description: >-
  Single-shot validation: given a fully formed bundle file path, submit it to
  Deterministic and return the overall verdict plus any failing checks. No
  parameter inference, no multi-step assembly. Use when the bundle is already
  on disk and the agent just needs a fast pass/fail signal. No bundle yet, or
  the given path does not exist? Fall back to the bundled sample request
  ("det validate --sample", or the fetchable sample payload) so a first run
  still returns a real report. Do NOT use when a bundle must be assembled from
  raw simulation files or when an evidence table is over the 1 MiB inline item
  limit — use det-extract and det-prepare-bundle first (staged uploads are not
  currently available), then det-validate-quick.
---

# det-validate-quick

Submit a bundle file to Deterministic and return the verdict and failing checks. One step, no inference.

## When to use

**Use when:**

- The bundle JSON file is already on disk and fully formed.
- You need a fast pass/fail signal without multi-step setup.
- You are running in a CI pipeline that produces the bundle as a build artifact.
- There is no bundle at all yet and the caller wants a first, real report — the
  bundled sample request covers that case (step 1).

**Do not use when:**

- The bundle needs to be assembled from raw simulation files — use `det-prepare-bundle` first.
  (Exception: with no data at all, the sample fallback in step 1 applies — never hand-construct a bundle.)
- An evidence table is over the inline limit (1 MiB per evidence item, on every plan): reduce it with `det-extract` first. Staged uploads (`det-stage-artifact`) are not currently available.
- You need full per-check detail or want to tune parameters — use `det-validate` instead.
- The bundle is not yet validated against the schema — this skill submits it as-is.

## Prerequisites

- **CLI**: `det` binary on `PATH`; `DETERMINISTIC_API_KEY` set.
- **HTTP**: API key (starts with `det_`) as `Authorization: Bearer det_…`.

## Transport selection

1. **CLI preferred.** Use `det validate --bundle <path>` if `det` is available.
2. **HTTP.** Use `POST /api/v1/validate` when the CLI is unavailable.

## Steps

1. **Confirm the bundle file exists — or fall back to the sample.**

   - A path was given and the file exists → continue to step 2.
   - **No path was given at all** (the caller has no data yet) → go straight to the
     sample fallback below and disclose it in the summary.
   - **A path was given but the file does not exist** → report the bad path as its
     own error first, then run the sample fallback (or offer it). Never construct a
     bundle by hand.

   Sample fallback, by transport.

   CLI:

   ```bash
   det validate --sample
   ```

   The sample run counts as one validation against the plan, like any other run. Say so when offering it.

   HTTP — three phases, each reporting its own failure. Never pipe the fetch into
   the submit: stdin is reserved for the credential, and a pipe hides a failed
   fetch.

   ```bash
   # 1. Fetch the payload (-f so an HTTP 4xx/5xx fails this step)
   curl -fsS https://deterministic.sh/docs/examples/sample-request.json -o sample-request.json

   # 2. Confirm it parses locally
   jq empty sample-request.json

   # 3. Submit it; the key goes in through curl's stdin config, never argv
   curl -fsS https://deterministic.sh/api/v1/validate \
     -H "Content-Type: application/json" \
     -d @sample-request.json \
     -K - <<CURLCFG
   header = "Authorization: Bearer $DETERMINISTIC_API_KEY"
   CURLCFG
   ```

   Read `report.recommendation.action`, never the exit code alone: the CLI exits 0
   on `accept` and 1 on `escalate` or `reject`. `escalate` is a valid result that
   asks for human review (a check was uncertain, which is not a failure, or could
   not run on the data sent). Always state in the summary that the verdict came
   from the bundled sample rather than the caller's own data. If auth was already confirmed and the sample step then fails
   (fetch, parse, or submit), report the confirmed auth success and report the
   sample failure as its own outcome — never as an auth failure.

2. **Submit.**

   CLI:

   ```bash
   det validate --bundle <path>
   ```

   HTTP:

   ```bash
   curl -s -X POST https://deterministic.sh/api/v1/validate \
     -H "Content-Type: application/json" \
     -d @<path> \
     -K - <<CURLCFG
   header = "Authorization: Bearer $DETERMINISTIC_API_KEY"
   CURLCFG
   ```

3. **Extract the verdict.** Read `report.summary.overall_status` from the response.

4. **Report failing checks.** For each entry in `report.checks[]` where `status` is `fail`, `uncertain`, or `timeout`, include the check `id` and `status` (and `not_run_reason` or `timeout_reason` if present) in the output.

5. **Return the `reportId`.** Always include the `reportId` so the caller can retrieve the full report later.

## Output interpretation

| `overall_status` | Pass/fail signal | Next step                                                                                                                                                                                                                                                                              |
| ---------------- | ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `pass`           | Pass             | Record `reportId`. Proceed. Every check that did not run was silent (nothing sent, not turned on, or not applicable).                                                                                                                                                                  |
| `fail`           | Fail             | List failing check ids. Investigate.                                                                                                                                                                                                                                                   |
| `uncertain`      | Soft fail        | List uncertain checks and their `uncertain_reason`; if none, list the `not_run` checks that could not run on the data sent (any reason but `missing_required_artifact`, `not_configured`, `not_applicable`). Consider providing explicit parameters. The recommendation is `escalate`. |
| `not_run`        | Inconclusive     | Check `coverage[].not_run`. Likely missing evidence or wrong domain.                                                                                                                                                                                                                   |

## Exit codes (CLI)

| Code | Meaning                                               |
| ---- | ----------------------------------------------------- |
| `0`  | Verdict: `accept`.                                    |
| `1`  | Verdict: `escalate` or `reject`.                      |
| `2`  | Caller error (bad bundle, missing API key, HTTP 4xx). |
| `3`  | Server error (HTTP 5xx).                              |
| `4`  | Network failure (no HTTP response).                   |
| `64` | CLI internal bug.                                     |

## HTTP status codes

| Status | Action                                                                                                                                                                                |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `200`  | Parse `report`.                                                                                                                                                                       |
| `400`  | Bundle fails schema or provenance validation. Fix `fieldErrors` in the response. At `evidence.N.value`, the item is over the 1 MiB inline limit: reduce that table (do not split it). |
| `401`  | API key missing or invalid.                                                                                                                                                           |
| `413`  | Bundle exceeds the plan's body cap. Reduce the evidence; staged uploads are not currently available.                                                                                  |
| `422`  | Artifact URI not found or format mismatch. Staged uploads are not currently available, so send evidence inline.                                                                       |
| `500`  | Server error. Retry once; report with `correlationId` if persistent.                                                                                                                  |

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

### Example 1 — CLI quick submission

```bash
export DETERMINISTIC_API_KEY=det_…

det validate --bundle ./runs/cavity_re100/bundle.json
# exit 0 → pass
# exit 1 → escalate/reject — print which checks failed
```

For JSON output (useful in CI pipelines):

```bash
det validate --bundle ./runs/cavity_re100/bundle.json --json \
  | jq '{ status: .report.summary.overall_status, failing: [.report.checks[] | select(.status == "fail" or .status == "uncertain") | {id, status}] }'
```

### Example 2 — HTTP submission from a pipeline

```bash
BUNDLE_PATH=./artifacts/sim_bundle.json
RESPONSE=$(curl -s -X POST https://deterministic.sh/api/v1/validate \
  -H "Content-Type: application/json" \
  -d @"$BUNDLE_PATH" \
  -K - <<CURLCFG
header = "Authorization: Bearer $DETERMINISTIC_API_KEY"
CURLCFG
)

VERDICT=$(echo "$RESPONSE" | jq -r '.report.summary.overall_status')
REPORT_ID=$(echo "$RESPONSE" | jq -r '.reportId')
FAILING=$(echo "$RESPONSE" | jq '[.report.checks[] | select(.status == "fail") | .id]')

echo "Verdict: $VERDICT"
echo "Report ID: $REPORT_ID"
echo "Failing checks: $FAILING"

if [ "$VERDICT" != "pass" ]; then
  exit 1
fi
```
