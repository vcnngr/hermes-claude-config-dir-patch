# Implementation

## Hermes v1.1.2

Upstream has a Claude CLI integration and an ambient login reader. The
Anthropic pool still treats that login as a singleton. This patch maps
explicit directories to separate rows in `agent/credential_pool/seeding.py`.
`agent/claude_accounts.py` handles scoped Keychain and file reads. The
runtime hands the chosen directory to Claude Code. Existing external-login
opt-outs still apply. The MCP bridge uses the active profile's home and
respects disabled toolsets. Kanban origin matching lives in
`gateway/kanban_watchers_notifier.py`.

Rules specific to this port:

- A scoped row with no expiry and no refresh token is a `claude setup-token`
  login. `CredentialPool` does not ask for its refresh: that would empty the
  pool and move the turn off the Claude Code runtime.
- `gateway/session_worker_construct.py` hands the resolved `credential_pool` to
  a managed worker. A worker started without a launch key has no other way to
  know which account directory its token belongs to, or to rotate.
- The MCP bridge receives a closed list of Kanban/session identity variables.
  Card ownership is checked from the environment, so without them every
  lifecycle call from a worker is refused. No other variable is forwarded.
- `MCP_TIMEOUT` defaults to 120000 ms for the Claude child. Claude Code drops an
  MCP server that has not answered in 30 s and runs the turn without it. A
  value already in the environment is kept.
- Usage goes through `queue_token_counts`; a managed worker's session store has
  no direct update.
- The turn ceiling resolves as env, `config.yaml`, the card's
  `max_runtime_seconds` (read-only from `HERMES_KANBAN_DB`), default. It is
  resolved once per turn into one monotonic deadline, and that instant, not a
  remainder, is what every attempt receives: after a 401/429 rotation the next
  account gets only the time left, even under a second. The silence budget
  starts over with each attempt. Zero and negative overrides are ignored.
- The count starts in `run_claude_code_turn`, once the prompt is composed and
  the budget resolved, just before the first account is selected. What comes
  earlier (agent construction, credential pool load, first imports, prompt
  assembly) is not counted; on a cold start that can add about a second to what
  the user waits.
- `ClaudeCodeSession.run_turn` checks the deadline after the status callback,
  the session setup, and the building of the command and environment, right
  before `Popen`. Past it no process starts, on the first attempt too. The start
  itself cannot be interrupted: if the time runs out during `Popen` the process
  exists, but it is not given the prompt and is terminated. A caller that passes
  only `timeout` gets that duration counted from its own call.
- What Claude sends is judged by its arrival. The stdout reader stamps each line
  with `time.monotonic()` as it queues it, under the queue's lock, and the read
  loop compares that stamp with the deadline before it parses the line:
  - an answer, a 401/429 or the end of the output that arrives at or past the
    deadline is dropped unread. The turn ends as `turn_timeout`, its process is
    terminated and the account is not rotated;
  - a line that arrived in time is not made late by being read late;
  - once an in-time answer has been accepted the stream is drained. Lines that
    arrive past the deadline are drained too, but they do not change the answer.
- "Arrival" is the moment a line enters the queue. The reader needs a short time
  between reading a line and queueing it. If the host stalls right there, an
  answer that was read just before the deadline counts as late.
- A user stop is judged by the time of the first request, recorded by `TurnStop`
  when it reaches this runtime. All the attempts of a turn share that record, so a
  stop between two accounts, or during the retry status, is kept:
  - before the deadline, the turn is interrupted, even if the loop notices later
    or the output ends after the deadline. It wins over an answer that arrived in
    time but has not been accepted yet;
  - at or past the deadline, the turn is failed with `turn_timeout`. This also
    holds when an in-time answer was still waiting to be read;
  - after an answer has been accepted, a stop at any time marks the turn
    interrupted, not failed, and the text of the answer is kept.
- The runtime's shared `TurnStop` is never replaced or cleared. A session built
  without one uses its own, which lasts for one call of `run_turn` and is replaced
  when that call returns or raises. A stop asked for between two calls, or before
  the first, ends the next call and is then spent.
- `ClaudeCodeSession.settle` is the one function that weighs a stop against the
  deadline. It is called before a start, when a start or the prompt write fails,
  before the prompt is written, before and after each wait on the queue, when the
  output ends without an answer, and in the account loop.
- The session ends its own process (deadline, silence, cleanup) through
  `_terminate`, which does not record a stop.
- `request_interrupt` does not know who asked. `AIAgent.interrupt()` also carries
  requests made by Hermes itself, such as a gateway shutdown, a lost turn lease,
  an inactivity watchdog or a parent agent. They count as a stop, as before.
- After a stop, or once the time is up, no new attempt starts and the account is
  not changed: a 401/429 handled past the deadline ends the turn as
  `turn_timeout` without reaching the credential pool. An account change already
  under way at that moment is completed, but no process starts with it.
- A stop that arrives before `run_claude_code_turn` begins (memory lookup, context
  compression) does not reach this runtime, as before.
- Outside the arrival rule: stderr lines carry no stamp, and the exit code is read
  after the output ends. They can only turn an attempt without an answer into an
  error, and a 401/429 found there passes the same checks before the next attempt.
  The silence budget is measured by the read loop, not by arrival.
- `api_calls` leaves out attempts whose prompt was withheld because the time was
  up or the user had stopped the turn. A start that fails for another reason, such
  as a missing executable, counts as one, as before.
- Not bounded by the deadline: up to 30 s of stream draining and 10 s of process
  shutdown after an attempt ends, handling the lines that arrived in time,
  writing the prompt to a process that never reads it, and a callback that
  blocks. The time they take counts, but they are not cut short.
- Draining stops 30 s after the answer. Lines still queued at that point can be
  lost, even if they arrived in time. The accepted answer is not affected.
- `timed_out` separates a deadline from an operator `/stop`, which also sets
  `interrupted`. Only the deadline sets `failed` and
  `failure_reason: turn_timeout`.
- `authority.sessions` is read over a snapshot in `gateway/session_local.py` and
  `gateway/plugin_keyless_inject.py`. Turn and plugin threads read it while the
  owner loop adds and drops sessions, which raised `dictionary changed size
  during iteration`. This defect is upstream's, not specific to Claude accounts.

## Problem

Unpatched Hermes reads one ambient Claude Code identity:

- process `CLAUDE_CONFIG_DIR`, otherwise `~/.claude`;
- historically, one unsuffixed macOS Keychain service;
- one pool row with `source: claude_code`.

That cannot represent several Claude Code logins inside one Hermes profile.
Changing a profile `.env` selects only one directory for the whole process.
Directly replaying borrowed OAuth tokens also does not reproduce Claude Code's
supported inference path.

## Design

Each `auth.json` row may include `claude_config_dir`. Hermes normalizes the
path and reads exactly that Claude Code credential source.

```text
auth.json row
  -> normalize config directory
  -> derive pool source id
  -> prefer config-scoped Hermes setup-token when present
  -> otherwise read Claude Code login Keychain/file credentials
  -> hydrate borrowed token in memory
  -> select/rotate through normal Anthropic pool
```

Claude-sourced pool rows switch inference to the official runtime
automatically. API-key-only rows stay on the direct Messages API. Explicit
configuration remains available:

```yaml
model:
  anthropic_runtime: claude_code
```

`claude_code_cli` remains a compatibility alias. `native` forces the direct
Messages API.

Runtime flow:

```text
selected pool entry
  -> pass its claude_config_dir to ClaudeCodeSession
  -> strip ambient Anthropic token/provider variables
  -> set child CLAUDE_CONFIG_DIR
  -> set child CLAUDE_CODE_OAUTH_TOKEN only for its selected setup-token
  -> send the compressed Hermes turn over stdin (not process arguments)
  -> run official claude -p with stream-json + partial messages
  -> Claude owns its native Bash/file/MCP agent loop
  -> relay text/reasoning/tool progress to Hermes as it arrives
  -> project completed assistant/tool events into Hermes session history
  -> compose standalone assistant blocks for complete gateway delivery
  -> classify 401/429 and rotate before tool execution only
     (within the same turn deadline on v1.1.2)
```

Turn bounding sits in the same read loop. Two budgets run in parallel:

```text
idle_deadline   refreshed by every byte Claude emits   default  900s
hard_deadline   refreshed by nothing                   default 3600s
```

Neither is sufficient alone. A wall-clock-only budget kills healthy long work,
which is what the original single deadline did — it was set once before the
loop and never reset. An idleness-only budget can never see a wedged turn,
because a tool stuck in a loop still emits `tool_progress` heartbeats that
would refresh it forever. The ceiling is aligned with the largest Kanban card
budget in real use, so a card is no longer handed a runtime allowance its own
turns cannot spend.

The idle check also requires an empty queue. Pending input is proof of life
that simply has not been dequeued yet, and a stalled consumer must not be read
as a silent producer.

Neither deadline can fire while a synchronous `on_text_delta` / `on_status`
callback blocks, because the checks run on the same thread. This predates the
two-budget model — the original single deadline had the same exposure — so the
ceiling is a bound on Claude's behaviour, not an unconditional one on the
caller's.

Once the terminal `result` arrives, both deadlines stop applying and the stream
is drained for up to `_POST_RESULT_GRACE`, so that what follows can still be
handled and the process can close its own pipe. On v1.1.2 a line that arrives past the ceiling is
drained without being used. A nonzero exit is likewise ignored after
`saw_result`, since past the grace period the kill was ours. The rule is that a
delivered answer is never retracted — the defect upstream fixed for the sibling
runtime in #58432. Breaking out of the loop at `result` instead would be
simpler and wrong: the Agent SDK models `result` as ending a turn, not
necessarily the run, so frames can legitimately follow it.

When a turn does end early it never emitted `result`, so `final_text` is empty
and the caller would deliver only the error string. The last completed
*standalone* assistant message is promoted into `final_text`. Text carrying
`tool_calls` is skipped: `_compose_claude_delivery_text` treats it as an
execution preamble, and salvage must not contradict that — an intention
delivered as an outcome is worse than an honest error. The text is promoted
verbatim, with no marker, so the caller's transcript de-duplication still
matches the projected message it came from; the caller appends the reason when
composing the user-facing response. The error stays set: unlike upstream's case
— a complete answer missing only its completion event — a cut turn may have
stopped mid-thought, so this is salvage, not success.

Cap classification is part of that last step. Claude Code does not fail when
the account is capped: the turn ends `exit 0`, `subtype: success`,
`is_error: false`, and the cap notice arrives as the assistant's reply. A
reader keyed on `is_error` therefore treats a cap as a real answer, so
`_is_limit_notice()` promotes such a turn to `429` before the rotation check:

```text
result payload
  -> is_error or subtype != success        -> error, status from api_error_status
  -> success but text is a cap notice      -> error, status 429
  -> status 429                            -> parse reset instant from the text
  -> forward message + reset_at to the credential pool
```

Detection matches the sentence *shape* (`you've hit/reached your <window>
limit`, `usage limit reached`) because the wording tracks the cap window, and
requires the notice to open a message of at most 300 characters. That bound is
what separates the cap itself from an agent reasoning about its own quota.

The parsed reset instant matters because the pool freezes an exhausted entry
for a fixed TTL — one hour for a 429 — unless handed an absolute reset time.
A weekly cap four days out would otherwise be re-selected hourly, each time at
the cost of a failed turn. Parsing is best-effort and rejects any reset beyond
a two-week horizon: returning nothing restores the TTL behaviour, while a
misparse would freeze a working credential.

For `~/.claude-work`:

```text
login keychain: Claude Code-credentials-<sha256(path)[:8]>
setup keychain: Hermes Claude Code setup-token-v2-<sha256(path)[:8]>
pool:           claude_code:<sha256(path)[:8]>
```

Default `~/.claude` retains `source: claude_code` for compatibility. Its
Keychain lookup tries the scoped service first, then the old unsuffixed service.
Alternative directories never fall back to the default service, preventing
cross-account borrowing.

Long-lived setup-tokens remain separate from Claude Code's refreshable login
item. Hermes stores their JSON payload over stdin using a fixed-path private
Security.framework helper. The stable executable identity gives macOS
Keychain a durable ACL without exposing the token in process arguments. Only
the selected Claude CLI child receives the token environment variable; the
Hermes MCP bridge remains credential-free. Missing, expired, or unreadable
setup-token items fall back to the matching normal Claude Code login.

## Runtime ownership boundary

Claude Code executes native tools. Projected tool calls are persistence records
only; Hermes never dispatches them again. This restores autonomous multi-step
work while preventing double execution.

Claude Code's terminal `result` event contains only its last assistant block.
When a substantive answer is followed by a control tool and a short epilogue
such as “Waiting”, Hermes composes the distinct standalone assistant blocks for
gateway delivery. Tool-call preambles remain progress-only, while every
substantive answer stays visible instead of existing only in session history.

The child runs in the Hermes session cwd with permission mode `auto` by
default. `HERMES_CLAUDE_PERMISSION_MODE` can override it. Interrupt/close
signals terminate the active CLI process.

Hermes capabilities without a Claude native equivalent are exposed through a
stdio MCP subprocess. The subprocess receives only active profile/toolset
scope, not OAuth tokens in command arguments. It re-exports profile MCP tools,
kanban, browser/web/vision, skills, cron, built-in memory, and session search.
Context-bound duplicates such as terminal/file tools, clarify, Hermes todo, and
Hermes delegation remain excluded; Claude Code supplies native equivalents for
execution, planning, and subagents.

The gateway binds both the routing key and durable `session_id` into the turn's
task-local context. The subprocess environment bridge carries that identity to
Claude Code and the Hermes MCP server. `kanban_create` persists it with the
task. On terminal Kanban events, the notifier resolves the stored session's
exact `SessionSource` and injects the internal wake only when platform, chat,
thread, participant, and profile still match. It never guesses `chat_type`, so
DM creators resume their existing session instead of a fresh group session.

Credential failover replays a turn only when no native tool has started. Once
Bash/Edit/MCP execution may have produced side effects, failure is returned as
partial instead of risking duplicate writes or commands.

## Persistence boundary

Claude Code credentials are borrowed sources. The v1.1.2 scoped pool loads
valid access tokens in memory. `auth.json` persists:

- id, label, auth type, priority, source;
- normalized `claude_config_dir`;
- expiry/status/request counters;
- non-reversible secret fingerprint.

It does not persist access or refresh tokens. On v1.1.2 Claude Code manages
renewal for scoped logins. Earlier ports include directory-specific refresh.

Hermes setup-tokens also never enter `auth.json`. Their config-scoped Keychain
items contain the token plus creation/expiry metadata and do not overwrite or
delete Claude Code's own login credentials.

## Source identity and removal

Scoped sources use `claude_code:<hash8>`. Existing pool deduplication,
suppression, cooldown, and removal can therefore operate independently per
account. A suppression for literal `claude_code` disables only implicit
default-directory discovery; scoped rows remain available.

## Touched upstream modules in the 0.x ports

- `agent/anthropic_adapter.py`: path normalization, service derivation,
  directory-aware reads/writes/refresh, setup-token Keychain storage.
- `agent/credential_pool.py`: schema alias, scoped hydration, source ranking,
  refresh/resync isolation.
- `agent/credential_sources.py`: removal matching for scoped source ids.
- `agent/transports/claude_code_session.py`: CLI lifecycle, stream parsing,
  event projection, tool progress, interrupt, and environment isolation.
- `agent/claude_runtime.py`: turn ownership, complete multi-block delivery,
  safe pool failover, persistence, memory sync, and usage accounting.
- `agent/transports/hermes_tools_mcp_server.py`: profile-scoped stateless
  Hermes/MCP capability bridge shared with external runtimes.
- `gateway/run.py`, `gateway/kanban_watchers.py`: durable session-id propagation
  and exact-origin Kanban wake routing.
- `hermes_cli/runtime_provider.py`: automatic runtime selection and native
  escape hatch.
- `agent/agent_init.py`, `agent/conversation_loop.py`,
  `agent/agent_runtime_helpers.py`, `run_agent.py`: selected-directory
  propagation, early external-runtime routing, rotation, and interruption.
- Focused runtime, gateway, Kanban, credential tests, and credential-pool docs.
