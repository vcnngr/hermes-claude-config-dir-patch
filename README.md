# Hermes multi-Claude Code auth patch

Small downstream patch adding multiple `CLAUDE_CONFIG_DIR` accounts to one
Hermes Anthropic credential pool and a streaming official Claude Code runtime.

Supported bases:

| Hermes | Upstream commit | Patch status |
|---|---|---|
| `v1.1.2` | `d8778557` | 438 tests passed on Linux; live Claude inference unverified |
| `v0.20.1 (2026.8.13)` | `3d34b191` | Tested, no live turn served yet |
| `v0.19.0 (2026.7.20)` | `3ef6bbd2` | Tested, live-validated |
| `v0.18.2 (2026.7.7.2)` | `226e8de8` | Tested, live-validated |

The installer checks the exact Git commit in `patches/manifest.json`.
Use a clean Hermes source checkout with the dependencies for that release.
If you already run a supported commit, skip this checkout step. Otherwise,
back up local changes and fetch the tag before selecting the v1.1.2 base:

```bash
cd ~/.hermes/hermes-agent
git fetch origin tag v1.1.2
git checkout --detach d8778557d325ba4ad5c7da02ec9717c7e7b72e66
```

Do not size that gap with `git rev-list --count` on the Hermes checkout: it is
a shallow clone, and the count it returns is meaningless.

## What it adds

- Multiple `claude_code` rows in one profile and one rotation pool.
- Per-row `claude_config_dir`; uppercase `CLAUDE_CONFIG_DIR` accepted as alias.
- macOS Keychain lookup using Claude Code's config-directory hash.
- Optional one-year `claude setup-token` credentials, stored in a separate
  config-scoped Hermes Keychain item and preferred over the 24-hour login.
- Linux support: the config-scoped setup-token store is Keychain-backed and
  therefore macOS-only, so on other platforms the selected entry's token is
  read from `<claude_config_dir>/.credentials.json` instead. Without this the
  runtime passes an empty `CLAUDE_CODE_OAUTH_TOKEN` and `claude -p` falls back
  to an interactive login.
- On v1.1.2, scoped rows borrow valid access tokens and leave login renewal
  to Claude Code. Sign in again in the affected directory if its login expires.
- Metadata and fingerprints in Hermes `auth.json`; no copied OAuth tokens.
- Backward-compatible default `~/.claude` behavior.
- Inference through official `claude -p --output-format stream-json`, using the
  selected entry's directory and, when configured, only that entry's
  `CLAUDE_CODE_OAUTH_TOKEN`.
- Real response deltas, native Bash/Read/Edit/Write agent loop, interrupts, and
  tool progress instead of a buffered chatbot-style completion.
- Complete multi-block response delivery when Claude answers, invokes a
  control tool such as `ScheduleWakeup`, then emits a short final epilogue.
- Enabled Hermes tools, profile MCP servers, memory, session search, and kanban
  bridged into Claude Code over a credential-free stdio MCP process.
- Durable gateway session identity bridged into the Claude/MCP subprocess, so
  Kanban completion events wake the exact originating DM/group/thread session.
- Automatic rotation to another configured directory on auth/rate-limit errors,
  including an expired Claude Code OAuth session. A turn is never replayed
  after a native tool starts, preventing duplicate side effects.
- Subscription caps reported as a *successful* turn are still rotated.
  `claude -p` answers a capped account with exit `0`, `subtype: success`, and
  the cap notice as its reply; untreated, the pool never sees a failure, the
  notice reaches the user as an answer, and callers record the turn as `OK`.
  A cap notice is recognised by sentence shape rather than by one wording, and
  only when it opens a short message, so an agent discussing its own quota is
  not mistaken for the cap.
- A parsed reset time (`resets Jul 31 at 4am (Europe/Rome)`) is forwarded to
  the pool, so a weekly cap freezes that row until it actually lifts instead of
  re-entering the pool after the generic one-hour 429 cooldown. Unparsable or
  implausible reset times fall back to that cooldown.
- A turn is bounded by silence, not by wall clock. Claude Code streams
  continuously — token deltas, tool starts, `tool_progress` heartbeats — so any
  healthy turn refreshes its budget however long the work runs. A separate
  absolute ceiling still ends a turn that never goes quiet, which idleness
  alone cannot see: a wedged tool keeps emitting progress. Defaults are 900s of
  silence and a 3600s ceiling, both overridable per call.
- On v1.1.2 the ceiling follows the work. `HERMES_CLAUDE_TURN_TIMEOUT` wins,
  then `agent.claude_code_turn_timeout` in `config.yaml`, then the serving
  Kanban card's `max_runtime_seconds`, then the default. The silence budget
  takes `HERMES_CLAUDE_IDLE_TIMEOUT` or `agent.claude_code_idle_timeout` and
  never exceeds the ceiling. An expired deadline is reported as a failed run
  with `failure_reason: turn_timeout`. An operator `/stop` is not, if it was asked
  for before the ceiling; from the ceiling on, the turn has timed out. The ceiling
  covers the whole turn: rotating to another account does not restart it, and no
  process starts if the time is already up when it is about to. An answer counts
  if its line was queued before the ceiling, even when it is handled later,
  unless a stop is asked for before it is; one that arrives after the ceiling is
  dropped. Process shutdown can still take longer;
  see `docs/IMPLEMENTATION.md`.
- On v1.1.2 Kanban workers carry the profile's credential pool and their card
  ownership into the Claude Code bridge, so they keep the right account
  directory, rotate on 401/429, and can complete or block their own card.
- On v1.1.2 setup-token logins stored in `.credentials.json` with `expiresAt: 0`
  and no refresh token count as valid instead of expired.
- Work already produced survives a cut turn. A turn that ends early never emits
  its terminal `result` payload, so the last completed assistant message is
  promoted to the response instead of the caller receiving only an error
  string. Only standalone prose qualifies: text attached to a tool call is an
  execution preamble, and delivering "I'll delete the obsolete files now" as an
  outcome would report work that may never have happened. The turn is still
  reported as failed and partial — this is salvage, not success.
- A delivered answer is never retracted. Once the terminal `result` arrives the
  deadlines stop applying, and the stream is drained for a short grace period
  so that what follows can still be handled (on v1.1.2, lines that arrive past the
  ceiling are drained but not used). A nonzero exit after that point does not
  become an error either, since past the grace period the process was killed by
  us. Previously a finished turn whose process was slow to exit could still be
  reported as a failure, discarding an answer already in hand.

Non-default source ids become `claude_code:<8-char-directory-hash>`. The
default directory keeps `source: "claude_code"`.

## Install

Latest stable installer release:
[Hermes Patch Installer v0.2.0](https://github.com/vcnngr/hermes-claude-config-dir-patch/releases/tag/installer-v0.2.0).

Preferred path: clone the immutable release tag, run the read-only doctor,
then install the manifest-pinned patch:

```bash
git clone --branch installer-v0.2.0 --depth 1 \
  https://github.com/vcnngr/hermes-claude-config-dir-patch.git
cd hermes-claude-config-dir-patch
git rev-parse HEAD
python3 scripts/hermes_patch.py doctor
python3 scripts/hermes_patch.py install
```

Check the printed commit against the release tag on GitHub.

The v1.1.2 fixes made after `installer-v0.2.0` are on `main` until the next
tag. The installer reports `incompatible` when the installed patch is not the
one in its manifest, so an earlier v1.1.2 patch has to be removed with the
checkout it came from before installing the newer one:

- installed from `installer-v0.2.0`: run `remove` from that checkout;
- installed from `main` at `7995d96` (patch SHA-256 `9f5912a5...`): run
  `remove` before pulling, or check that commit out again to do it.

```bash
git fetch origin
git checkout --detach 7995d96
python3 scripts/hermes_patch.py remove
git checkout main
git pull --ff-only
python3 scripts/hermes_patch.py install
```

The installer accepts only a manifest-listed Hermes commit, verifies the local
patch SHA-256, refuses overlapping checkout changes, and is idempotent. It
does not download code at runtime or touch profile data during installation.
GitHub also provides source ZIP and TAR archives on the release page.

Patch SHA-256, per base:

```text
v0.18.2  497d641040a2b72a7cdd93b8108012f2aab4c73fafa1b075c3d9c290baf8da9c
v0.19.0  3bf6a0ee3df30b95c4c744bd9d831ba4b862fccbeff3d9e68b25666d9572d1dd
v0.20.1  1050ea650bc002cb00cb87e8c0a3fe32751b479e51800022180e2885a5d6bf35
v1.1.2   fbd34a14ce898c6ae6ccb51cfb9b1de3a30106fd381a36871db001376927d5af
```

## Configure one Hermes profile

Create a backup, then add metadata-only rows to one profile:

```bash
python3 scripts/hermes_patch.py configure-profile \
  --profile YOUR_PROFILE \
  --claude-dir ~/.claude-team \
  --claude-dir ~/.claude-personal \
  --label claude-team \
  --label claude-personal
```

The command shows the proposed mapping and asks before writing. It preserves
unrelated rows, removes token fields from matching rows, and stores the backup
under the Hermes data directory. Equivalent JSON shape:

```json
{
  "credential_pool": {
    "anthropic": [
      {
        "id": "cc-work",
        "label": "claude-team",
        "auth_type": "oauth",
        "priority": 0,
        "source": "claude_code",
        "claude_config_dir": "~/.claude-team"
      },
      {
        "id": "cc-personal",
        "label": "claude-personal",
        "auth_type": "oauth",
        "priority": 1,
        "source": "claude_code",
        "CLAUDE_CONFIG_DIR": "~/.claude-personal"
      }
    ]
  }
}
```

Each directory must either be authenticated with Claude Code or have the
optional setup-token below. Hermes reads its matching credential on pool load.

### Optional one-year setup-token

Use the Python interpreter from the patched Hermes checkout for this command.
If your environment is named `.venv`, substitute it for `venv` below.

Claude Code's `setup-token` flow creates an inference-only OAuth token with a
one-year lifetime. The guided command displays each profile label and config
directory, launches the official flow sequentially, accepts the token through
a hidden prompt, and verifies the scoped Keychain round trip:

```bash
~/.hermes/hermes-agent/venv/bin/python scripts/hermes_patch.py setup-tokens \
  --profile YOUR_PROFILE \
  --slot 1
```

Repeat with another `--slot`, or use `--all` to walk every configured row. The
optional browser account hint is display-only and is never stored.

Manual fallback for one directory:

```bash
CLAUDE_CONFIG_DIR=~/.claude-team claude setup-token

cd ~/.hermes/hermes-agent
CLAUDE_CONFIG_DIR=~/.claude-team venv/bin/python - <<'PY'
import getpass
import os

from pathlib import Path

if Path("agent/claude_accounts.py").is_file():
    from agent.claude_accounts import store_claude_code_setup_token
else:
    from agent.anthropic_adapter import store_claude_code_setup_token

store_claude_code_setup_token(
    getpass.getpass("Paste setup-token (hidden): "),
    os.environ["CLAUDE_CONFIG_DIR"],
)
print("Stored in macOS Keychain")
PY
```

The patch compiles a private fixed-path Keychain helper with `xcrun swiftc` on
first use. This is required because macOS ACLs bind secret access to the
requesting executable.
The token travels over stdin, is readable only through that helper, and is
injected only into the selected Claude CLI child. Hermes MCP subprocesses do
not receive it. If no valid setup-token exists, Hermes falls back to Claude
Code's normal refreshable login for that directory.

`claude auth status` may not expose setup-token identity and is not used as a
validity gate. Setup-tokens do not support Remote Control; see the official
[Claude Code authentication documentation](https://code.claude.com/docs/en/authentication).

Claude-sourced Anthropic pool rows select the official runtime automatically.
No per-profile config edit is required, so the behavior applies consistently
to every Hermes profile using `claude_config_dir` rows.

An explicit equivalent setting is:

```yaml
model:
  provider: anthropic
  anthropic_runtime: claude_code
```

Legacy `claude_code_cli` is accepted and upgraded to the full agent runtime.
API-key-only Anthropic rows keep the normal Messages API. To force the direct
Messages runtime for a Claude-sourced row, set `anthropic_runtime: native`.

To exclude implicit `~/.claude` discovery while retaining scoped rows:

```json
{
  "suppressed_sources": {
    "anthropic": ["claude_code"]
  }
}
```

## Verify

Read-only installer/profile diagnosis:

```bash
python3 scripts/hermes_patch.py doctor --profile YOUR_PROFILE
```

For v1.1.2 use the [isolated test instructions](docs/TESTING.md#hermes-v112).

Legacy Hermes 0.x regression suite:

```bash
cd ~/.hermes/hermes-agent
venv/bin/pytest -q \
  tests/agent/transports/test_claude_code_session.py \
  tests/run_agent/test_claude_code_runtime.py \
  tests/agent/transports/test_hermes_tools_mcp_server.py \
  tests/agent/test_credential_pool_routing.py \
  tests/agent/test_credential_pool.py

venv/bin/pytest -q \
  tests/hermes_cli/test_runtime_provider_resolution.py \
  tests/run_agent/test_run_agent.py

venv/bin/pytest -q \
  tests/agent/test_anthropic_keychain.py \
  tests/agent/test_anthropic_adapter.py \
  tests/agent/test_credential_pool.py \
  tests/hermes_cli/test_auth_commands.py

venv/bin/pytest -q \
  tests/gateway/test_session_env.py \
  tests/gateway/test_kanban_notifier.py \
  tests/gateway/test_internal_event_bypass_pairing.py \
  tests/tools/test_kanban_tools.py \
  tests/agent/transports/test_hermes_tools_mcp_server.py \
  tests/agent/transports/test_claude_code_session.py \
  tests/run_agent/test_claude_code_runtime.py

HERMES_HOME=~/.hermes/profiles/YOUR_PROFILE hermes auth list anthropic
```

Expected shape:

```text
anthropic (2 credentials):
  #1  claude-team      oauth  claude_code:xxxxxxxx
  #2  claude-personal  oauth  claude_code:yyyyyyyy
```

## Update Hermes, then reinstall

If the updater refuses a dirty checkout, remove only this patch first:

```bash
cd hermes-claude-config-dir-patch
python3 scripts/hermes_patch.py remove
hermes update
python3 scripts/hermes_patch.py install
```

If the new Hermes commit is not listed in `patches/manifest.json`, installation
stops safely. Check whether upstream now provides equivalent behavior; port
and test a new versioned patch before reinstalling.

Never use `git reset --hard` for this workflow: the Hermes checkout may contain
unrelated local work. If upstream adds equivalent support, test upstream and
retire the downstream patch.

## Test results

On v1.1.2, 438 Hermes tests passed on Linux, with 31 macOS-only tests skipped,
and 13 installer tests passed. A clean checkout
returned to its original state after install, repeat install and removal.
Gateway startup was verified. Live Claude inference remains unverified.

### Earlier Hermes versions

The two primary adapter/pool/runtime/MCP groups passed `707` tests on the
supported base. The credential-hydration group passed `342`; the focused
gateway/Kanban/runtime group passed `167`. Groups overlap. Coverage includes
real FastMCP schema dispatch, streaming, safe failover, interrupt, persistence,
complete multi-block delivery, exact originating-session wake, cap notices
delivered as successful turns, and the no-double-execution boundary.

The installer suite passed `11` tests. A clean temporary checkout at the exact
supported commit completed install, status, Python compilation, `14` focused
Hermes tests, removal, and clean-tree verification.

On 2026-07-15, an explicitly authorized profile passed a live end-to-end
canary. One expired OAuth directory returned 401, Hermes rotated to the next
directory, Claude Code executed Bash exactly once (`STREAM_CODE_OK`), streamed
tool progress, and returned `CANARY_OK`. No other profile made a live Anthropic
request.

The Kanban session-wake fix was validated without a live Anthropic request and
without modifying profile or board data.

On 2026-07-16, the user completed the official setup-token flow for four
config-scoped accounts. Local checks confirmed four distinct Keychain items,
roughly 365-day expiry, and exact runtime selection. A user-originated live
message confirmed end-to-end operation; the maintenance process itself made
no Anthropic inference request.

## License

MIT. Hermes Agent is copyright Nous Research; see [LICENSE](LICENSE).

## Maintainer documentation

- [Implementation](docs/IMPLEMENTATION.md)
- [Automated installer](docs/INSTALLER.md)
- [Maintenance runbook](docs/MAINTENANCE.md)
- [Testing](docs/TESTING.md)
