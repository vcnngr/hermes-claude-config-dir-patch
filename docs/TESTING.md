# Testing

## Turn ceiling: card-derived budget and honest timeout reporting

The silence/ceiling split below fixed the 900s wall. The residual is the
ceiling itself, and it showed up in `kanban.db` as a wall, not a distribution.
Run durations across `1480` recorded runs:

| Band | Runs | Min | Max |
|---|---|---|---|
| `<5m` | 439 | 0s | 299s |
| `5-15m` | 642 | 300s | 898s |
| `15-30m` | 293 | 901s | 1778s |
| `30-58m` | 59 | 1804s | 3413s |
| `58-62m` | **35** | 3606s | 3670s |
| `>62m` | 6 | 3793s | 11449s |

Outcome of those 35: `34 crashed`, `1 completed`, mean `3643s`. Below 3500s
the board runs `876 completed` against `319 crashed`. Above it, nothing
completes. Every one of the 34 carried the same error:

```text
worker exited cleanly (rc=0) without calling kanban_complete or kanban_block
— protocol violation
```

Two distinct defects produced that, and the misdiagnosis is the worse one.

**The ceiling was a constant.** `_DEFAULT_TURN_TIMEOUT = 3600.0` was, per its
own comment, "aligned with the largest Kanban card budget actually in use".
That alignment expired: `max_runtime_seconds` on the board now reads
`(null) 972 | 3000 24 | 3600 9 | 2400 8 | 10800 7 | 3300 5`. Seven cards are
budgeted for three hours and could not finish however well they behaved — the
board granted three hours, the turn died at one. The ceiling now resolves
operator setting first (`HERMES_CLAUDE_TURN_TIMEOUT`, then
`agent.claude_code_turn_timeout`), then the serving card's own
`max_runtime_seconds`, then the default. The card is read straight from the
board: the dispatcher exports `HERMES_KANBAN_TASK` and `HERMES_KANBAN_DB` but
not the budget, and adding an env for it would have widened the patch into
`hermes_cli/kanban_db.py`. Verified against the live board — a real card at
`10800` resolves to `10800.0`, and an env override to `7200` outranks it.

**An expired deadline did not say it had failed.** `run_claude_code_turn`
returned `completed=False, partial=True, error=...` and nothing else. `cli.py`
gates the worker exit code on `result.get("failed")`, which was never set, so
the worker exited `0`. `_classify_worker_exit` sees only the exit code, maps
`0` to `clean_exit`, and — the task still being `running` — files a protocol
violation whose retry guidance is *"If the prior run already did the work,
verify it and report the result via kanban_complete"*. Precisely wrong for a
turn killed mid-flight. The result now carries `failed` and
`failure_reason: turn_timeout`.

A `timed_out` flag on `ClaudeTurnResult` carries this. `interrupted` could not:
an operator `/stop` sets it too, and a cancellation is not a failed run.

Two design points worth recording:

- The silence budget is clamped to the ceiling. A budget above it can never be
  reached, so every wedged turn would be reported as "slow" rather than
  "stuck" — the operator would read the wrong diagnosis.
- A zero or negative override falls through to the next source rather than
  being honoured. A ceiling of zero expires the turn before Claude emits its
  first byte, so an operator typo would silently disable the runtime.

Fourteen regression tests, both new guarantees verified by mutation: disabling
the `failed` stamp fails `test_timed_out_turn_is_reported_as_a_failed_run`, and
reverting the `run_turn` call to its no-argument form fails
`test_the_resolved_budget_reaches_the_session`. The board read is covered for
a missing database and for an absent card, both falling back to the default —
no turn may fail because a status query did not answer.

Suite counts after the change, against the `v0.20.1` baselines below:

| Group | before | after |
|---|---|---|
| adapter/pool/runtime/MCP | `120` | `134` |
| runtime provider + run_agent | `301` | `301` |
| credential hydration | `193` | `193` |
| gateway/Kanban/runtime | `103` | `117` |

`745` tests, no failures. The two `+14` groups share the same two test files.
The generated patch still applies forward on a pristine `3d34b191` worktree and
reproduces the tested tree byte-for-byte across all 25 files.

Not attempted: a dedicated exit-code sentinel for a timeout, alongside
`KANBAN_RATE_LIMIT_EXIT_CODE`, which would let the dispatcher requeue a
timed-out card without spending its failure budget. That needs
`hermes_cli/kanban_db.py` and `cli.py`, neither of which the patch touches
today, and the exit-code fix already removes the false protocol violation.

## Turn-timeout fix

Measured on the production host before changing anything: `134` occurrences of
`Claude Code turn timed out after 900s` across `555` Kanban task logs, with
`108` cards hitting at least one — **19.5%**. Steady at 1–16 per day over
twelve days, so not a datable regression. One card (`t_6c2f6633`) took three
consecutive hits: 45 minutes burned, restarting from scratch each time. The
interactive gateway path is far milder — `14` of `1195` turns, 1.2% — because
Telegram turns are short; the damage concentrates in long agentic Kanban work.

Kanban card budgets in `kanban.db` cluster at 1800–3600s, so the turn wall was
2–4× lower than the runtime allowance the board hands the card.

The delivered symptom is worth recording because it is easy to misread in
logs: the error string is exactly 37 characters, so a timed-out turn appears as
`response ready: time=903.5s api_calls=1 response=37 chars` — a plausible-looking
short answer, not an obvious failure.

Seven regression tests cover the behaviour. An adversarial review of the first
draft (Codex, static analysis) raised nine findings; the four that survived
verification against the code are worth recording, because each was a real
defect the original tests could not have caught:

- Breaking out of the loop at the terminal `result` was unsafe. The Agent SDK
  models `result` as ending a *turn*, not necessarily the run, so frames can
  legitimately follow. Replaced with: stop enforcing deadlines after `result`,
  keep draining for a grace period.
- With that break, a `result` followed by a slow exit hit `proc.wait(timeout=5)`
  → `kill()` → nonzero return code → error, status 500. A delivered answer was
  converted into a failure. Now guarded by `not saw_result`.
- Salvage promoted text attached to `tool_calls`. Since
  `_compose_claude_delivery_text` explicitly treats that as an execution
  preamble, a cut turn could deliver "I'll delete the obsolete files now" as
  its outcome. Salvage now requires standalone prose.
- Appending the reason to `final_text` defeated the caller's transcript
  de-duplication, which compares for equality, writing the same prose twice.
  The marker moved to the caller's response composition.

The test fake was also wrong in a way that hid the second point: its `wait()`
returned 0 while the process was still alive, so the wait/kill path was never
exercised. It now raises `TimeoutExpired`, and models both real behaviours —
exiting after `result`, or lingering.

Two findings were verified as pre-existing rather than introduced here: a
blocking synchronous callback can stall both deadlines (the original single
deadline had the same exposure), and salvage can surface completed text that
newer in-flight deltas were superseding. Both are documented in
`docs/IMPLEMENTATION.md` rather than fixed.

### Second review round

The corrections were resubmitted for review. Two of them had introduced new
defects, and one of the new tests proved nothing:

- The `not saw_result` guard added for the delivered-answer case was too broad.
  `saw_result` is set as soon as a `result` frame appears, before its content
  is examined, so an empty `result` frame plus a nonzero exit passed both error
  branches and became a **silent empty success**. Now gated on
  `result.final_text` — a frame that carried nothing is not an answer.
- Deriving "this was salvaged" from *error set and text present* was wrong: an
  ordinary error result puts the same string in `final_text` and `error`, so
  the caller rendered it twice — `X\n\n[X]` — including the subscription-cap
  notice, whose readability was the point of fixing it in the first place.
  There is now an explicit `salvaged` flag on the result.
- `test_pending_output_is_not_mistaken_for_silence` passed with the queue guard
  removed, so it proved nothing. Sleeping a little per frame cannot expire the
  idle budget, because each dequeue refreshes it. Rewritten so one callback
  blocks past the whole budget while the producer fills the queue behind it.
  Verified by mutation: it now passes with the guard and fails without it.

The idle predicate was also tightened. `empty()` alone is racy — the reader can
enqueue just after it returns True — so expiry now requires two consecutive
observations, giving the poll in between a chance to see what landed.

Round-two suite counts, v0.18.2 / v0.19.0:

| Group | v0.18.2 | v0.19.0 |
|---|---|---|
| adapter/pool/runtime/MCP | `141` + `575` | `149` + `589` |
| credential hydration | `342` | `348` |
| gateway/Kanban/runtime | `176` | `199` |

Suite counts with the fix, v0.18.2 / v0.19.0:

| Group | v0.18.2 | v0.19.0 |
|---|---|---|
| adapter/pool/runtime/MCP | `139` + `575` | `147` + `589` |
| credential hydration | `342` | `348` |
| gateway/Kanban/runtime | `174` | `197` |

The seven timing-sensitive tests were run five times consecutively with no
flake. Margins are deliberately wide — a 0.2s stream gap against a 2s idle
budget — rather than tight enough to be scheduler-dependent.

Both patches also pass `git apply --check` forward on pristine checkouts of
their respective bases.

### Retracted: the "flaky test on v0.19.0"

An earlier revision of this file recorded
`TestRetryAfterCap::test_multi_pool_rotates_before_retry_after_sleep` as
intermittently failing on the `v0.19.0` base, and attributed it to upstream.
That was wrong, and the cause was the test harness, not the code.

Those runs executed `v0.19.0` source against the `v0.18.2` virtualenv, because
`hermes update` had not been run yet. With the venv matched to the base, the
test passes 20/20 in isolation and the whole group passes.

The full suite on the production install after the upgrade:

| Group | Result |
|---|---|
| adapter/pool/runtime/MCP | `147` |
| runtime provider + run_agent | `589` |
| credential hydration | `348` |
| gateway/Kanban/runtime | `197` |

1281 tests, no failures. There is no known flaky test on either base.

### Running the suites after `hermes update`

The regenerated venv has no dev dependencies, and `pytest` must not be
installed into a production install to work around that. Build a separate
harness and put it on `PYTHONPATH` so Hermes' own dependencies still come from
its venv:

```bash
python3 -m venv /tmp/hermes-testvenv
/tmp/hermes-testvenv/bin/pip install pytest==9.0.2 pytest-asyncio==1.3.0
SP=$(ls -d /tmp/hermes-testvenv/lib/python*/site-packages)
cd ~/.hermes/hermes-agent
env -u CLAUDE_CONFIG_DIR PYTHONPATH="$SP" venv/bin/python -m pytest -q <targets>
```

Pin both to the versions in `pyproject.toml`'s `dev` extra. `pytest-asyncio` is
not optional: without it every async test fails with
`PytestUnknownMarkWarning: Unknown pytest.mark.asyncio`, which looks like 14
gateway failures and is not.

## v0.19.0 live validation, 2026-07-30

The local install was moved from `v0.18.2` to `v0.19.0` and the base is now
live-validated. Sequence, with the gateway stopped throughout:

1. Confirmed no Kanban card was `running` or `ready` before stopping anything.
2. Timestamped backup of every `auth.json` and `config.yaml` — 27 files.
3. Reversed the previously installed patch. The installer refused the new one
   (`patch cannot be reversed cleanly`), correctly: the checkout carried the
   older patch. The installed version was recovered from git history, verified
   to reverse cleanly, and removed with that file.
4. `hermes update`, then the base was moved to the manifest commit — see the
   trap below.
5. Installed the `v0.19.0` patch. `Overlapping: 0 file(s)`.
6. Verified the installed tree byte-for-byte against the clone that had passed
   the suites. The regenerated venv no longer carries `pytest`, and it was not
   added to a production install; file identity is the stronger check anyway.
7. Live turn on a throwaway profile seeded with two credential rows:

   ```
   $ hermes -p v19probe -z "Run the shell command: printf V19_OK…"
   I don't see the shell command output yet — let me run it.
   V19_OK                                                    (14s)
   ```

   Real turn through `acp://claude-code`, native Bash executed once, and the
   multi-block delivery path exercised. Profile deleted; the other fourteen
   were untouched.
8. Restarted the `cz-claude` gateway: Telegram connected, no traceback.

### Trap: `hermes update` does not stop on the release tag

It tracks upstream `main`. Here it landed on `8defb9fd`, which the installer
refused as an unsupported base — the fail-closed guard working. The gap is not
small: `3ef6bbd2..8defb9fd` is 4745 files and ~439k lines, and the patch does
not apply there. `git rev-list --count` reported `1`, which is wrong; the
Hermes checkout is a shallow clone, so its ancestry counts are meaningless.
Verify with `git diff --stat` between the two commits instead.

The fix is to check out the commit named in `patches/manifest.json` after
updating, before installing.

## v0.20.1 port result

Ported onto a throwaway clone of upstream `3d34b191` (`v0.20.1 (2026.8.13)`).
The local install was already sitting on that commit, unpatched: an earlier
`hermes update` had moved it there and taken the patch with it, while the
gateways kept serving from the patched code still resident in memory. Nothing
live was touched during the port.

Upstream churn on the patched files is large — `gateway/run.py` alone moves
±21,814 lines between `3ef6bbd2` and `3d34b191` — but the patch's own surface
absorbed it well. `git apply --check` failed on 16 of 25 files; `--3way` left
14 files with 17 conflicting hunks, 5 of them in source and the rest in tests.

Upstream still has no native support: `claude_config_dir` / `CLAUDE_CONFIG_DIR`
does not appear anywhere under `agent/`, `hermes_cli/`, `gateway/`, or
`website/docs`, and `agent/transports/` has a `codex_app_server_session.py`
with no Claude Code counterpart.

Reconciliations worth recording:

- `_read_claude_code_credentials_from_keychain` — upstream added
  `encoding='utf-8', errors='replace'` to the `security` call at exactly the
  point where the patch replaces the hardcoded service with the per-directory
  service list. Both kept: the list from downstream, the decoding hardening
  from upstream.
- `gateway/kanban_watchers.py` — upstream rewrote the whole wake block (push
  vs non-push delivery, `deliver_wake`, `chat_type` persisted on the
  subscription row, pre-advance ordering with cursor rewind). The downstream
  intent was re-expressed inside that structure rather than replacing it: the
  origin recovered from the task's durable session id now *overrides* the
  reconstructed `SessionSource` when it resolves to the same destination.
  The v0.19.0 behaviour of refusing a non-matching origin was deliberately
  dropped — with upstream's ordering the wake is the delivery on a wake-only
  subscription, so refusing it loses the event. It now falls back to the
  reconstruction, which upstream made faithful by persisting `chat_type`.
- The origin lookup is wrapped so an absent or bare `session_store` degrades
  to the reconstruction instead of raising. Upstream's own
  `test_notifier_wakeup_uses_subscription_chat_type` builds a runner via
  `GatewayRunner.__new__` with no store at all, and would otherwise have hit
  the new lookup.
- `run_agent.py` — upstream restructured `interrupt()` around a redirect lock
  plus hard-cancel admission, and replaced `_apply_client_headers_for_base_url`
  with `_reapply_route_client_config`, which also recomputes TLS material.
  Both upstream shapes kept; the Claude Code session interrupt was re-added
  alongside upstream's Codex branch, and the `claude_config_dir` client kwarg
  is set before the route reapply (which only pops the `ssl_*` keys, so it
  survives).

`git apply --3way` anchored several hunks into the wrong place in files with
heavy churn, presenting upstream-deleted code as a downstream addition. In
`gateway/run.py` it spliced `_set_session_env` into the middle of the update
streaming function; the real hunk there is a single line
(`session_id=context.session_id`). In four test files it resurrected tests
upstream had deleted, and in `tests/agent/test_credential_pool.py` it
duplicated one. Every such hunk was discarded and reapplied by content.

### A defect the port exposed

`CredentialPool.has_available_alternative` — added by this patch, not upstream
— read `self._available_entries()` as a single sequence. It returns the pair
`(available, pending_refresh)`, so the method iterated the two lists
themselves and raised `AttributeError: 'list' object has no attribute 'id'`
on every 429 that reached it with a real pool; the `current is None` branch
also returned True unconditionally, since a 2-tuple always has length 2. It
did not take `self._lock`, which every other `_available_entries` caller must.

Every v0.19.0 test stubbed the method, so the real implementation was never
executed and the defect shipped. It is on the cap-failover path
(`recover_with_credential_pool`), which is precisely the behaviour the Linux
nodes are waiting for. Fixed here by destructuring the pair under the lock and
reading the cursor through `_current_unlocked`.

Three downstream tests needed rewriting rather than reapplying, because the
behaviour they asserted had moved:

- `test_first_429_rotates_when_alternative_is_available` asserted the old
  `mark_exhausted_and_rotate(status_code, error_context)` signature; upstream
  now also passes `api_key_hint` and `failure_reason`.
- `test_multi_pool_rotates_before_retry_after_sleep` asserted
  `time.sleep` was never called. Upstream now polls on sub-second backoffs
  elsewhere, and with `time.sleep` patched those wall-clock-bounded waits spin
  instead of blocking (≈44k calls of ≤0.05s). The assertion was narrowed to
  the claim actually under test: no wait of a second or more. The same test
  also had to set `agent.api_key` to the selected credential's key — upstream
  attributes the failure by key rather than by the `current()` pointer, so the
  placeholder fixture key benched the wrong entry and rotated back onto the
  credential that had just 429'd.
- `test_recover_with_single_pool_retries_first_429`'s pool stub gained
  `entries()`, which upstream's recovery path now calls.

### Adversarial review, and two defects it found

The port was submitted to an independent review (Codex, read-only, against
both the working tree and the generated patch). It cleared
`anthropic_adapter.py`, `credential_pool.py`, `gateway/run.py`, and the
interrupt merge in `run_agent.py`, and raised two substantive findings. Both
were verified against the code before being accepted, and both are real:

- **Kanban origin override discarded routing discriminators.** The
  `_same_destination` predicate compared platform, chat, thread, `user_id`
  and profile — but adopting the origin replaces upstream's reconstruction
  *wholesale*, and that reconstruction also carries `chat_type`,
  `user_id_alt` and `scope_id`. `build_session_key()` keys on all three:
  Slack's `scope_id` comes *before* the chat and user ids, and participant
  isolation prefers `user_id_alt` over `user_id`. So a stored origin from a
  different workspace, or from a different member sharing a legacy
  `user_id`, passed validation and was adopted — silently crossing the
  tenant/participant boundary that upstream's `_wake_scope_id` exists to
  enforce. The predicate now compares `scope_id` unconditionally, compares
  the participant alt-first, and lets an *explicitly persisted* `chat_type`
  veto. A row that never stated a `chat_type` still defers to the origin:
  the reconstruction is only guessing `"group"` there, and that legacy row
  is precisely the case this recovery exists to serve.
- **`claude_config_dir` survived rotation onto a config-less entry.** Both
  credential-swap branches assigned the kwarg only when the new entry had a
  directory, and never cleared it otherwise. `_selected_claude_config_dir`
  reads `_client_kwargs` before consulting the pool and falls back to
  `~/.claude` only when the key is absent, so a benched account's directory
  outranked the new credential's own identity — reachable with an ordinary
  mixed pool, since API-key rows legitimately carry no directory. Both
  branches now clear it. Like `has_available_alternative`, this is patch
  text carried unchanged from v0.19.0, not something the port introduced.

Four regression tests were added and each was verified by mutation — the
predicate reverted to its pre-fix form fails all three Kanban tests, and
removing the kwarg clear fails the rotation test.

Three test-quality findings were also accepted:

- The `long_waits` assertion in
  `test_multi_pool_rotates_before_retry_after_sleep` proved nothing. The
  Retry-After wait is a `while time.time() < sleep_end` loop polling the
  interrupt flag every 200ms, so no single sleep is ever ≥ 1s and the
  assertion held even when the wait *was* taken. It now counts 200ms polls:
  honouring 900s needs ~4500, a rotation skips the loop. Mutation-checked by
  forcing `has_available_alternative` to False — the test then spins on the
  real backoff instead of passing, which is the regression shape.
- `test_pool_exhaustion_returns_false` asserted only the return value, which
  a path that never consulted the pool would also satisfy. It now pins that
  `mark_exhausted_and_rotate` was attempted and that no swap followed.
- The mismatch test's rationale cited wake-only delivery while configuring
  `notify+wake`. The wording now says what the test actually pins — the
  source substitution — and leaves the wake-only ordering to upstream's
  tests.

One finding was noted and not acted on: `test_credential_pool_routing.py`
stubs the pool entirely, so it cannot catch a regression in the real
`has_available_alternative`. That coverage lives in
`test_run_agent.py::TestRetryAfterCap`, which drives a real `CredentialPool`
— and is what surfaced the tuple-destructuring crash in the first place.

Suite results on the ported clone, run with the `v0.20.1` venv over
`PYTHONPATH`:

| Group | v0.20.1 |
|---|---|
| adapter/pool/runtime/MCP | `120` |
| runtime provider + run_agent | `301` |
| credential hydration | `193` |
| gateway/Kanban/runtime | `103` |

717 tests, no failures. The totals are well below the v0.19.0 numbers, which
is upstream restructuring rather than lost coverage — verified by collecting
each shared file on a pristine `3d34b191` worktree and on the ported tree:

| File | upstream | ported |
|---|---|---|
| `tests/agent/test_credential_pool.py` | 59 | 60 |
| `tests/agent/test_anthropic_adapter.py` | 95 | 97 |
| `tests/agent/test_anthropic_keychain.py` | 9 | 16 |
| `tests/hermes_cli/test_auth_commands.py` | 19 | 20 |
| `tests/agent/test_credential_pool_routing.py` | 17 | 17 |
| `tests/run_agent/test_run_agent.py` | 244 | 246 |
| `tests/gateway/test_kanban_notifier.py` | 9 | 12 |
| `tests/gateway/test_session_env.py` | 9 | 10 |
| `tests/agent/transports/test_hermes_tools_mcp_server.py` | 8 | 10 |

Every file is at or above upstream. `test_credential_pool_routing.py` matches
at 17 because the patch replaces upstream's
`test_first_429_sets_retry_flag_no_rotation` with the downstream policy it
contradicts — a rotation when an alternative exists.

`git apply --check` passes forward on a pristine `3d34b191` worktree, and
applying the generated patch there reproduces the tested tree byte-for-byte
across all 25 files.

## v0.19.0 port result

Ported onto a throwaway clone of upstream `v2026.7.20` (`3ef6bbd2`); the local
install stayed on `v0.18.2` throughout. Same four groups, run with the
`v0.18.2` venv over `PYTHONPATH`:

| Group | v0.18.2 | v0.19.0 |
|---|---|---|
| adapter/pool/runtime/MCP | `132` + `575` | `140` + `589` |
| credential hydration | `342` | `348` |
| gateway/Kanban/runtime | `167` | `190` |

The higher counts are upstream's own added tests in the same files, not new
downstream ones. `git apply --check` also passes forward on a pristine
`v2026.7.20` checkout, which is the path the installer takes.

Of 25 patched files, 24 applied unchanged. Only
`agent/transports/hermes_tools_mcp_server.py` conflicted, 3 hunks of 11.

One reconciliation is worth recording because a test caught it. Upstream
independently solved the problem our `_apply_json_schema_signature()` existed
for, via `_signature_from_schema()` — better, since it maps JSON types to
Python types and sets annotations. Dropping our helper for theirs looks
correct and is half right: their signature governs how FastMCP *invokes* the
tool, while the schema FastMCP then derives from it is lossy — `minimum`,
enum members, and descriptions do not survive the round-trip through Python
annotations. `test_real_fastmcp_uses_authoritative_schema_and_normal_kwargs`
fails on exactly that. The port therefore keeps upstream's signature synthesis
*and* re-applies the post-registration `registered.parameters` override, which
governs what the client sees. Both, not either.

## Automated regression suite

Installer regression suite:

```bash
cd /path/to/hermes-claude-config-dir-patch
python3 -m pytest -q tests/test_hermes_patch_installer.py
```

Current result: `11 passed, 0 failed`. Coverage includes exact-commit and
SHA-256 gating, idempotent install/remove, dirty-file protection, preservation
of unrelated changes, metadata-only profile writes, backups, path-traversal
rejection, malformed-profile handling, dry runs, and explicit setup-token slot
selection.

An end-to-end installer run used a temporary clean worktree at upstream commit
`226e8de8`. Install, status, Python compilation, `14` focused Hermes tests,
remove, and final clean-tree checks passed. It did not modify a real profile,
read or write real credentials, or make a live Anthropic request.

Current adapter/runtime regression commands:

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
```

Current result: `132 passed, 0 failed` and `575 passed, 0 failed` (`707`
total) across these two groups.

Unset `CLAUDE_CONFIG_DIR` when running the credential-pool tests. Five tests in
`tests/agent/test_credential_pool.py` assert that the default row is selected
first and fail when the ambient shell exports a scoped directory, because the
pool then discovers `claude_code:<hash8>` instead. This is host leakage, not a
regression:

```bash
env -u CLAUDE_CONFIG_DIR venv/bin/pytest -q tests/agent/test_credential_pool.py
```

The older credential hydration regression set remains useful:

```bash
venv/bin/pytest -q \
  tests/agent/test_anthropic_keychain.py \
  tests/agent/test_anthropic_adapter.py \
  tests/agent/test_credential_pool.py \
  tests/hermes_cli/test_auth_commands.py
```

Current result: `342 passed, 0 failed`.

The session-identity/Kanban wake regression set is:

```bash
venv/bin/pytest -q \
  tests/gateway/test_session_env.py \
  tests/gateway/test_kanban_notifier.py \
  tests/gateway/test_internal_event_bypass_pairing.py \
  tests/tools/test_kanban_tools.py \
  tests/agent/transports/test_hermes_tools_mcp_server.py \
  tests/agent/transports/test_claude_code_session.py \
  tests/run_agent/test_claude_code_runtime.py
```

Current result: `167 passed, 0 failed`.

Coverage includes:

- config-scoped Keychain service selection;
- one-year setup-token storage over stdin, never process arguments;
- setup-token priority with directory-matched login fallback;
- selected-token injection into only the matching Claude CLI child;
- legacy fallback only for default directory;
- explicit credential-file read/write directory;
- uppercase input alias normalization;
- two scoped accounts hydrated in one pool;
- no access/refresh token persistence in `auth.json`;
- scoped refresh/resync and removal matching;
- existing Anthropic/Nous credential-pool regressions.

Runtime coverage includes:

- real incremental text/reasoning callbacks from `stream-json`;
- native tool start/completion projection without Hermes re-execution;
- stdin prompt delivery and exact `CLAUDE_CONFIG_DIR` environment isolation;
- active profile toolset propagation into the Hermes MCP bridge;
- profile MCP, memory, session-search, kanban, and stateless tool exposure;
- clean 401/429 credential rotation;
- rotation when a subscription cap arrives as a successful `exit 0` turn, and
  no rotation when an agent merely writes about its own quota;
- reset-time parsing for dated, time-only, and year-crossing cap notices, with
  a fallback to the pool cooldown on an unparsable or out-of-horizon reset;
- a capped turn reported as failed, not completed, when no spare credential
  remains;
- no turn replay after native tool execution may have side effects;
- subprocess interrupt/close handling and session persistence.
- complete delivery when an answer precedes a control-tool/wakeup epilogue;
- durable gateway `session_id` propagation into child/MCP environments;
- exact DM/group/thread origin recovery for internal Kanban completion wakes;
- fail-closed refusal when a task session and notification destination differ;
- credential tests isolated from the operator's host Keychain.

## Real local hydration test

Use only one explicitly authorized test profile:

```bash
HERMES_HOME=~/.hermes/profiles/YOUR_AUTHORIZED_PROFILE hermes auth list anthropic
```

Expected: the default `claude_code` row plus one distinct
`claude_code:<hash8>` row for every configured alternative directory. Current
validation covered default plus three alternatives in one profile.

Safe assertions:

- distinct runtime credential values in memory;
- each persisted fingerprint matches the corresponding scoped Keychain item;
- no `access_token` or `refresh_token` keys in profile `auth.json`;
- only the explicitly authorized profile changed.

For the 2026-07-15 runtime validation, the user explicitly authorized one
profile. The first selected directory returned HTTP 401; Hermes rotated to the
next directory. Official Claude Code then executed one Bash canary, persisted
`STREAM_CODE_OK`, and returned `CANARY_OK`. No other profile made a live
Anthropic request. Future tests still require explicit authorization.

The 2026-07-15 Kanban session-wake change used temporary test databases only;
it made no live Anthropic request and changed no profile or real board data.

The 2026-07-15 multi-block delivery fix used synthetic Claude stream events
only; it made no live Anthropic request and changed no profile or board data.

On 2026-07-16, the user explicitly completed official `claude setup-token`
authorization for four configured directories in one authorized profile.
Safe local checks confirmed four readable, distinct Keychain items, future
expiry, and exact per-directory runtime selection. The user then confirmed a
live end-to-end response. The maintenance process made no live Anthropic
inference request, and the same shared credentials were not tested against any
other profile.

Do not print token values. Do not make a live Anthropic inference request
unless the user explicitly authorizes usage consumption.

## Patch integrity

On the patched checkout:

```bash
cd ~/.hermes/hermes-agent
PATCH=~/Documents/claude/hermes-claude-config-dir-patch/patches/v0.18.2/hermes-claude-config-dir-multipool.patch
git apply --check --reverse "$PATCH"
shasum -a 256 "$PATCH"
```

On a clean matching checkout, replace `--reverse` with a normal
`git apply --check`.
