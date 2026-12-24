---
name: det-onboard
description: >-
  First-run setup guide for new Deterministic users. Use when a user is
  starting with Deterministic for the first time and needs to verify
  installation, configure credentials, and understand which skills to use for
  each phase of the validation workflow. Trigger phrases: "get started with
  deterministic", "set up deterministic", "first time using deterministic",
  "how do I use deterministic", "I just got a deterministic API key", "where do
  I start", "onboard me to deterministic". Do NOT use when the user already has
  working credentials and is experiencing errors — use det-troubleshoot
  instead. Do NOT use for internal developer setup of the Deterministic
  codebase itself.
---

# det-onboard

Walk through the first-time setup for Deterministic: verify the CLI installation, configure credentials, and understand the available skills for each phase of the validation workflow.

## When to use

**Use when:**

- Starting with Deterministic for the first time.
- Missing CLI or credentials and unsure how to set them up.
- Wanting an overview of which skill to use at each step.

**Do not use when:**

- Credentials are already configured and a specific command is failing — use det-troubleshoot.
- Setting up the Deterministic application codebase itself (developer context).

## Transports

This onboarding skill covers both CLI and HTTP. Step 1–3 guide CLI installation and auth; the skill overview in Step 4 covers all transports.

## Steps

### Step 1 — Verify the CLI is installed

```bash
det --version
```

If the command is not found:

1. Install the CLI globally (published with npm provenance; verify with
   `npm audit signatures` if desired):

   ```bash
   npm install -g @deterministic-sh/cli
   ```

   If this stops with `EACCES` (npm exit code 243), Node is installed
   system-wide and the user cannot write to its global directory. Do not use
   `sudo`. Install under the home directory instead:

   ```bash
   mkdir -p ~/.local/bin
   npm config set prefix ~/.local
   npm install -g @deterministic-sh/cli
   export PATH="$HOME/.local/bin:$PATH"
   ```

2. Confirm it is on `$PATH`:

   ```bash
   which det
   det --version
   ```

   (Working inside the Deterministic monorepo itself? The in-repo build also
   works: `npm run build -w @deterministic-sh/cli`, then substitute
   `node <repo-root>/packages/cli/dist/cli.js` for `det` in later steps.)

Validating a bundle that is already built needs only `det`. Turning a native solver file (VTU, OpenFOAM, Nastran OP2/F06, MAPDL RST and the others `det-extract` lists) into a bundle with `det extract` or `det prepare` also needs `uv` on `PATH`; `det` does not install it and exits 2 with the install link when it is missing. See `det-extract` §Prerequisites for the install step and the one-time reader download.

The CLI is not required for HTTP or MCP integrations; skip to Step 2 if you are only using those transports.

### Step 2 — Check for existing credentials

Check whether an API key is already configured:

```bash
# Check for environment variable (presence only — never print the full key)
[ -n "$DETERMINISTIC_API_KEY" ] && echo "DETERMINISTIC_API_KEY is set" || echo "DETERMINISTIC_API_KEY is not set"

# Check for credentials file
det auth whoami
```

If `det auth whoami` prints a host, key, and source — credentials are ready. Skip to Step 4.

If either shows nothing or an error, continue to Step 3.

### Step 3 — Configure credentials

**Option A — no account yet: sign up from the CLI**

```bash
det auth signup
# Confirm code: BCDF-GHJK
# Open: https://deterministic.sh/device?code=BCDF-GHJK
# Saved credentials to ~/.config/deterministic/credentials.json
```

A person approves once in a browser, after checking that the page shows the same confirm code. On a machine with no browser (a container, a remote shell) add `--no-browser` and open the printed URL on any other device.

**Option B — an account exists: sign in through the browser**

```bash
det auth login --device
```

The same handoff as Option A, and `--no-browser` works the same way. An agent shows the person the code and the URL and waits; it never asks for the key. `det-auth` has the exit codes and what to do when the account is at its API key limit.

**Option C — a key is already in hand (CI and scripted environments)**

```bash
export DETERMINISTIC_API_KEY=det_…
```

or store it in the credentials file with paste-key login (`det auth login`, no-echo prompt; see `det-auth`). Keys are issued from the Deterministic dashboard at `https://deterministic.sh`.

Verify whichever option was used:

```bash
det auth whoami
# source: file   (Options A and B)   or   source: env   (the environment variable)
```

Do not put the API key in a URL, shell history line, or script argument. Use the environment variable or the credentials file.

### Step 4 — Available skills and their purpose

Use these skills for each phase of the validation workflow:

| Skill                | Transport          | Use for                                                                                       |
| -------------------- | ------------------ | --------------------------------------------------------------------------------------------- |
| `det-auth`           | CLI                | Sign up, sign in, verify, or clear API credentials.                                           |
| `det-extract`        | local (needs `uv`) | Reduce a native solver file and build a bundle from it with `det prepare`.                    |
| `det-prepare-bundle` | local (no network) | Assemble a `ValidationRequest` JSON bundle by hand from CSV, JSON or Parquet evidence.        |
| `det-stage-artifact` | HTTP               | Not currently available (staged uploads answer `404`); reduce evidence to fit inline instead. |
| `det-validate`       | CLI / HTTP / MCP   | Submit a validation bundle and receive a structured report.                                   |
| `det-validate-quick` | CLI / HTTP         | Spot-check a ready bundle — or the bundled sample when there is none.                         |
| `det-list-reports`   | CLI, HTTP, MCP     | List and filter historical validation reports.                                                |
| `det-troubleshoot`   | CLI / HTTP / MCP   | Diagnose errors, decode exit codes, and handle rate limits.                                   |

The primary workflow for most agents is: build a bundle (`det-extract` with `det prepare` for a solver file, `det-prepare-bundle` for evidence already in tables) → `det-validate` → inspect report. Evidence goes inline: each evidence item is limited to 1 MiB on every plan, so reduce a larger table with `det-extract` first (staged uploads are not currently available).

### Step 5 — Run a test validation

Once credentials are configured, verify end-to-end connectivity with the bundled
sample request — a real benchmark case (fully developed laminar pipe flow)
shipped inside the CLI and served at
`https://deterministic.sh/docs/examples/sample-request.json`. Nothing to author,
no data of the user's own required.

CLI:

```bash
det validate --sample --pretty
```

The sample run is a real validation: it counts as one validation against the plan, the same as a run on the user's own data. Run it once to confirm the setup, not repeatedly.

Any returned report confirms the setup. Branch on `report.recommendation.action`,
never on the exit code alone: `det` exits 0 on `accept` and 1 on `escalate` or
`reject`. `escalate` asks for human review because a check was uncertain or
could not run on the data sent; uncertain is not fail, and exit 1 is not a setup
error. Exit codes `2` or `4` _do_ indicate an auth or network problem — use
det-troubleshoot.

HTTP (no CLI available) — three phases, each reporting its own failure. Never
pipe the fetch straight into the submit: stdin is reserved for the credential,
and a pipe hides a failed fetch.

```bash
# 1. Fetch the payload (-f so an HTTP 4xx/5xx fails this step)
curl -fsS https://deterministic.sh/docs/examples/sample-request.json -o sample-request.json

# 2. Confirm it parses locally before submitting
jq empty sample-request.json

# 3. Submit it; the key is fed through curl's stdin config, never through argv
curl -fsS https://deterministic.sh/api/v1/validate \
  -H "Content-Type: application/json" \
  -d @sample-request.json \
  -K - <<CURLCFG | jq '.report.summary'
header = "Authorization: Bearer $DETERMINISTIC_API_KEY"
CURLCFG
```

A `200 OK` with `summary.overall_status` confirms connectivity, whatever
the recommendation is; read it as on the CLI path.

If auth was already confirmed in Step 2 or Step 3 and this step then fails
(fetch, parse, or submit), report the confirmed auth success and report the
sample failure as its own outcome — never as an auth failure. Say in the summary
that the run used the bundled sample rather than the user's own data.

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

### Example 1 — Full first-time setup with CLI

```bash
# Step 1: verify CLI
det --version

# Step 2: no credentials yet
det auth whoami  # exits 2

# Step 3: no account yet, so sign up; a person approves the code in a browser
det auth signup --no-browser
det auth whoami
# host: https://deterministic.sh
# api key: det_ab…<redacted>
# source: file

# Step 5: test validation on the bundled sample (exit 0 or 1 means a report came back; uses one validation)
det validate --sample --pretty
```

### Example 2 — HTTP-only setup (no CLI required)

```bash
# Step 2: check env var (presence only)
[ -n "$DETERMINISTIC_API_KEY" ] && echo "set" || echo "not set"

# Step 3: set it if missing (replace with your actual key)
export DETERMINISTIC_API_KEY="$YOUR_API_KEY"

# Step 5: fetch the sample, check it, then submit it
curl -fsS https://deterministic.sh/docs/examples/sample-request.json -o sample-request.json
jq empty sample-request.json
curl -fsS "https://deterministic.sh/api/v1/validate" \
  -H "Content-Type: application/json" \
  -d @sample-request.json \
  -K - <<CURLCFG | jq '.report.summary'
header = "Authorization: Bearer $DETERMINISTIC_API_KEY"
CURLCFG
```

A `200 OK` with `summary.overall_status` confirms connectivity — an `escalate`
recommendation on the sample is the expected result.
