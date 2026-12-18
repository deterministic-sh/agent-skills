---
name: det-auth
description: >-
  Configure and verify Deterministic API credentials. Use when an agent needs
  to create an account, sign in through the browser, store an API key, clear
  stored credentials, verify which credentials are active, or understand how
  the CLI resolves API keys and hosts. Trigger phrases: "authenticate", "sign
  up for deterministic", "create an account", "set up API key", "log in to
  deterministic", "det auth signup", "det auth login", "det auth whoami",
  "clear credentials", "which API key is being used", "what host am I
  connected to". Do NOT use for
  diagnosing failed API calls — that is det-troubleshoot. This skill covers the
  CLI transport only; HTTP and MCP callers configure auth by setting the
  DETERMINISTIC_API_KEY environment variable and passing the Authorization
  header directly.
---

# det-auth

Create an account, sign in, and verify or clear Deterministic API credentials using the `det auth` CLI subcommands.

## When to use

**Use when:**

- Setting up credentials for the first time, with or without an existing account.
- Signing in on a machine with no browser (a container, a remote shell).
- Checking which host and API key are currently active.
- Removing stored credentials before switching accounts or hosts.
- Scripting CI authentication via environment variable.

**Do not use when:**

- Debugging a 401 error from an existing integration — use det-troubleshoot.
- Calling the HTTP or MCP API directly — set `DETERMINISTIC_API_KEY` in the environment and pass `Authorization: Bearer $DETERMINISTIC_API_KEY` in requests.

## Transport

CLI only. HTTP and MCP callers do not use these commands; they read credentials from the environment and construct `Authorization` headers themselves.

## Prerequisites

- `det` CLI installed and on `$PATH`. Verify with `det --version`.
- A person who can approve a sign-in in a browser (for `det auth signup` and `det auth login --device`), or an API key already issued from the Deterministic dashboard at `https://deterministic.sh` (for the environment variable and paste-key login). No key is needed to start: `det auth signup` creates the account and its first key.

## Credential resolution order

When any `det` command runs, the CLI resolves the API key and host in this priority order:

| Priority    | API key source                             | Host source                                   |
| ----------- | ------------------------------------------ | --------------------------------------------- |
| 1 (highest) | `$DETERMINISTIC_API_KEY` env var           | `--host` flag                                 |
| 2           | `~/.config/deterministic/credentials.json` | `$DETERMINISTIC_HOST` env var                 |
| 3           | —                                          | `credentials.json` `host` field               |
| 4 (lowest)  | —                                          | `https://deterministic.sh` (built-in default) |

`XDG_CONFIG_HOME` overrides the `~/.config` base directory when set.

## Host validation rules

The CLI enforces these scheme rules before sending any bearer-carrying request:

- `https://` — always accepted.
- `http://` — accepted only for loopback destinations: `localhost`, `127.0.0.1`, `[::1]`, and any `*.localhost` subdomain (covers Portless local dev URLs).
- All other schemes, and any URL containing `user:password` userinfo, are rejected with exit code 2.

Never embed an API key in a host URL or pass it as a command-line argument.

## Which command to use

| Situation                                            | Command                                                 |
| ---------------------------------------------------- | ------------------------------------------------------- |
| No account yet                                       | `det auth signup`                                       |
| An account exists, no key on this machine            | `det auth login --device`                               |
| Either of the above on a machine with no browser     | add `--no-browser`                                      |
| A key is already in hand (CI, a provisioning script) | `DETERMINISTIC_API_KEY`, or pipe it to `det auth login` |

## Commands

### `det auth signup [--host <url>] [--no-browser]`

Create an account and its first API key with one browser approval. `det auth login --device [--host <url>] [--no-browser]` runs the same handoff for an account that already exists; the choice between signing up and signing in is made in the browser.

```bash
det auth signup --no-browser
# Confirm code: BCDF-GHJK
# Open: https://deterministic.sh/device?code=BCDF-GHJK
# Or visit https://deterministic.sh/device and enter the code.
# Check that the browser shows the same code before approving.
# Waiting for browser approval…
# Saved credentials to /home/user/.config/deterministic/credentials.json
# Run: det validate --sample
```

```bash
det auth login --device --no-browser
```

- The command prints a confirm code and a URL, then waits. A person opens the URL in any browser, on any device, and approves. On a TTY the CLI also tries to open the browser itself; `--no-browser` only prints the URL, which is what a container or remote shell needs.
- **The code in the browser must match the code the command printed.** Approving a page that shows a different code gives a key to whoever started that other session.
- The API key and the internal device code are never printed. The key is written to the same credentials file paste-key login writes, with the same file modes.
- Neither command reads stdin or prompts for the host. The host comes from `--host`, then `$DETERMINISTIC_HOST`, then the built-in default. A value piped to `det auth login --device` is ignored.

When an agent drives this: run the command, show the person the confirm code and the URL exactly as printed, and wait for the command to exit. Never ask the person for the key, and never read, print or copy the credentials file. Confirm the result with `det auth whoami`.

Exit codes:

| Code | Meaning                                                                                                                                             |
| ---- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0    | Approved; the key was issued and saved.                                                                                                             |
| 2    | The session expired before approval, the sign-in was denied, the account is at its API key limit, the host is invalid, or the file was not written. |
| 3    | Server error: the API failed or returned a response the CLI could not trust.                                                                        |
| 4    | Network failure, or the command was interrupted.                                                                                                    |

If the account is at its API key limit, the approval page says so before the person approves: have them revoke an unused key on the dashboard's Billing page first, then approve. If they approve anyway, the command exits 2; have them revoke a key there, then run the command again. If the command ends with a warning that a key may have been issued (contact was lost mid-way), have the person check the dashboard and revoke any key they do not recognize.

### `det auth login [--host <url>]`

Paste-key mode, the default with no flags: prompt for an API key that already exists and write it to `~/.config/deterministic/credentials.json` with mode `0600` (file) and `0700` (parent directory).

On a TTY, the host prompt defaults to `https://deterministic.sh`; press Enter to accept the default. The API key prompt is no-echo. In pipe mode (non-TTY), the host is resolved from `--host` or `$DETERMINISTIC_HOST` without prompting; stdin carries the API key as a single line.

```bash
det auth login
# Host [https://deterministic.sh]: <Enter>
# API key: (no echo)
# Saved credentials to /home/user/.config/deterministic/credentials.json

det auth login --host https://staging.deterministic.sh
# API key: (no echo)
```

Pipe mode (CI):

```bash
printf '%s' "$DETERMINISTIC_API_KEY" | det auth login --host https://deterministic.sh
```

Exit codes: `0` on success, `2` on invalid host or missing key.

### `det auth logout`

Remove the credentials file at `~/.config/deterministic/credentials.json`. Does not affect environment variables.

```bash
det auth logout
```

Exit code: `0` if the file was removed or did not exist, `2` on a file-system error.

### `det auth whoami`

Print the active host, a redacted version of the API key, and which source provided it.

```bash
det auth whoami
# host: https://deterministic.sh
# api key: det_ab…<redacted>
# source: env
```

The key display:

- The full key value is never printed: for a key Deterministic issues, `det auth whoami` shows the first 6 characters — the same prefix the dashboard's key list shows — followed by `…<redacted>`; any other value shows bare `api key: <redacted>`.

`source` is `env` when `$DETERMINISTIC_API_KEY` is set; `file` when credentials come from `credentials.json`.

Exit codes: `0` on success, `2` when no credentials are found.

## Environment variables for headless / CI use

```bash
# Set the API key — preferred over storing in a file for CI environments.
export DETERMINISTIC_API_KEY=det_…

# Override the host without using --host on every command.
export DETERMINISTIC_HOST=https://deterministic.sh
```

Never put the API key value in a URL, a shell history line, a log file, or a script argument. Use environment variables or the credentials file.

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

### Example 1 — First-time setup with no account, on a machine with no browser

```bash
det auth signup --no-browser
# Confirm code: BCDF-GHJK
# Open: https://deterministic.sh/device?code=BCDF-GHJK
# (a person opens the URL, checks the code matches, and approves)
# Saved credentials to /home/user/.config/deterministic/credentials.json

det auth whoami
# host: https://deterministic.sh
# api key: det_ab…<redacted>
# source: file
```

### Example 2 — CI environment variable, verify active credentials

```bash
export DETERMINISTIC_API_KEY=det_…

det auth whoami
# host: https://deterministic.sh
# api key: det_ab…<redacted>
# source: env
```

The `env` source means the environment variable takes precedence over any stored credentials file.
