# Hermes multi-Claude Code auth patch

Small downstream patch adding multiple `CLAUDE_CONFIG_DIR` accounts to one
Hermes Anthropic credential pool and a streaming official Claude Code runtime.

Supported bases:

| Hermes | Upstream commit | Patch status |
|---|---|---|
| `v0.20.1 (2026.8.13)` | `3d34b191` | Tested, live-validated |
| `v0.19.0 (2026.7.20)` | `3ef6bbd2` | Tested, live-validated |
| `v0.18.2 (2026.7.7.2)` | `226e8de8` | Tested, live-validated |

The installer selects the entry matching the checkout's exact `HEAD`, so both
bases stay installable and an older installation stays recoverable.

`hermes update` does not stop on the release tag. It tracks upstream `main`,
which is thousands of commits past it, so the patch will not apply and the
installer refuses the base as unsupported. That refusal is the guard working.
Check out the commit named in `patches/manifest.json` before installing:

```bash
cd ~/.hermes/hermes-agent
git checkout 3d34b1916dac5bec5bbf9e9c0d3fd19e921728c0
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
- Refresh/sync written back only to the matching Claude config directory.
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
  silence and a 3600s ceiling.
- The ceiling follows the work, not a constant. An operator setting wins first
  (`HERMES_CLAUDE_TURN_TIMEOUT`, then `agent.claude_code_turn_timeout` in
  `config.yaml`); otherwise a Kanban worker inherits its own card's
  `max_runtime_seconds`. A card budgeted for three hours used to be handed a
  one-hour turn and could not finish however well it behaved. The silence
  budget takes the same overrides (`HERMES_CLAUDE_IDLE_TIMEOUT`,
  `agent.claude_code_idle_timeout`) and is clamped to the ceiling, since a
  budget that can never be reached would report every wedged turn as merely
  slow.
- An expired deadline is reported as a failed run. The result carries
  `failed` and `failure_reason: turn_timeout`, so the CLI exits non-zero.
  Without that the worker exited `0` and the Kanban reaper — whose only
  evidence is the exit code — filed the turn as "exited cleanly without
  calling `kanban_complete`: protocol violation", then told the retry the work
  had probably succeeded and only the paperwork was skipped. The opposite of
  what happens to a turn killed mid-flight. An operator `/stop` sets
  `interrupted` but not `timed_out`, and is not reported as a failure.
- Work already produced survives a cut turn. A turn that ends early never emits
  its terminal `result` payload, so the last completed assistant message is
  promoted to the response instead of the caller receiving only an error
  string. Only standalone prose qualifies: text attached to a tool call is an
  execution preamble, and delivering "I'll delete the obsolete files now" as an
  outcome would report work that may never have happened. The turn is still
  reported as failed and partial — this is salvage, not success.
- A delivered answer is never retracted. Once the terminal `result` arrives the
  deadlines stop applying, and the stream is drained for a short grace period
  so nothing that follows is lost. A nonzero exit after that point does not
  become an error either, since past the grace period the process was killed by
  us. Previously a finished turn whose process was slow to exit could still be
  reported as a failure, discarding an answer already in hand.

Non-default source ids become `claude_code:<8-char-directory-hash>`. The
default directory keeps `source: "claude_code"`.

## Install

Latest stable installer release:
[Hermes Patch Installer v0.1.0](https://github.com/vcnngr/hermes-claude-config-dir-patch/releases/tag/installer-v0.1.0).

Preferred path: clone the immutable release tag, run the read-only doctor,
then install the manifest-pinned patch:

```bash
git clone --branch installer-v0.1.0 --depth 1 \
  https://github.com/vcnngr/hermes-claude-config-dir-patch.git
cd hermes-claude-config-dir-patch
git rev-parse HEAD
python3 scripts/hermes_patch.py doctor
python3 scripts/hermes_patch.py install
```

Expected release commit:

```text
e6cfbefcd16adc96bd43d79b77d49eb297876472
```

The installer accepts only a manifest-listed Hermes commit, verifies the local
patch SHA-256, refuses overlapping checkout changes, and is idempotent. It
does not download code at runtime or touch profile data during installation.
GitHub also provides source ZIP and TAR archives on the release page.

Patch SHA-256, per base:

```text
v0.18.2  497d641040a2b72a7cdd93b8108012f2aab4c73fafa1b075c3d9c290baf8da9c
v0.19.0  3bf6a0ee3df30b95c4c744bd9d831ba4b862fccbeff3d9e68b25666d9572d1dd
v0.20.1  9119642f866cfbfeab024355270e699ef4d5f9e5cfc86de7823ee38a26a774d1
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

Claude Code's `setup-token` flow creates an inference-only OAuth token with a
one-year lifetime. The guided command displays each profile label and config
directory, launches the official flow sequentially, accepts the token through
a hidden prompt, and verifies the scoped Keychain round trip:

```bash
python3 scripts/hermes_patch.py setup-tokens \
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

Hermes regression suite:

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

## Test result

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
