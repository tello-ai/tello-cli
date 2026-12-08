# Changelog

## 0.2.1 (2026-12-08)

- Dropped `missingVariables`: the API now places a crew call even when some
  of its variables are missing (each is left blank in the greeting and read
  as `(미확인)` in member instructions). Human mode no longer prints a
  `missing variables:` line or its hint, and the READMEs, the coding-agent
  guide and the design doc no longer list the code.

## 0.2.0 (2026-11-19)

Built on `github.com/tello-ai/tello-go` v0.3.0 (WS protocol `1.0`).

- Reworded the help of every command and flag. `tello agent` help no longer
  says "a agent"; `agent update` and `crew update` explain `webhookUrl` (call
  event webhooks: events are not signed; the optional authentication header,
  extra headers and timeout are set in the portal's webhook tab, not through
  the API) with examples; `delete`
  help names the refusals (`agentInUse`, `crewInUse`, `toolInUse`,
  `defaultToolProtected`); `auth login` and `init` gained a description, and
  get, create, update, delete, `call get|end|list` and `crew generation`
  gained examples.
- The READMEs and the coding-agent guide describe `webhookUrl` the same way.
- The coding-agent guide and READMEs describe connecting a callee to the
  user: create without `--wait`, poll `call get` until `inProgress`, then
  `call transfer --to <user's number>`.
- Guide, skill file, READMEs and the `calleeNotVerified`/`callerNotVerified`
  hint now say the verified-callee rule applies only to accounts without an
  assigned outbound number (Free plan); accounts with one can call any
  number. `tello doctor` reports installed skill files as outdated until
  `tello init` refreshes them.
- Added `tello tool list|get|create|update|delete` and
  `get|create|update|delete` for `tello agent` and `tello crew` (`list`
  unchanged). `--body` takes a JSON object, `@file` or `-` for stdin; ids and
  bodies are checked before any request. Writes go live for the next call at
  once. Creates send an idempotency key (random unless `--idempotency-key`,
  reported in `data.idempotencyKey` on failure); a lost response, Ctrl-C or
  an undocumented 5xx on a write is `writeOutcomeUnknown` (exit 8), and
  `delete` accepts the API's empty `204`.
- Added `crew generate --goal <text> [--wait]` and `crew generation <id>`.
  `--wait` streams `cli.status` lines with `generationId`; a failed job exits
  8 with its `error.code` (`crewGenerationFailed`, `crewDeployFailed`, …);
  `--timeout` stops waiting with `crewGenerationRunning` (exit 75), and
  `crewGenerationInProgress` (another goal running, `data.id`) is exit 75.
- Added `call draft create|revise|confirm` for agents that generate outbound
  scenarios. Confirm places a real, billed call and returns the call; draft
  ids are validated like call ids (`cd_` and a positive integer).
- `call create` with `--agent`/`--crew` sends per-call settings:
  `--max-duration-seconds`, and for agents only `--instructions`, `--ivr-goal`,
  `--ivr-opening-message`, `--notify-on-end`. Agent-only settings with
  `--crew`, durations outside 30–1800 and any of them on WebSocket calls are
  usage errors.
- `call transfer` adds `--mode cold|warm`, `--agent-app`, `--plan`
  (`transferPlan`) and `--message`. `call transfer <id> --to <number>` sends
  the same request body as before.
- New REST error codes are classified: `insufficientScope` and `ipNotAllowed`
  are auth errors (exit 3, previously 5); `upstreamUnavailable`,
  `toolConflict` and `crewGenerationInProgress` are temporary (exit 75);
  `writeOutcomeUnknown` is server (exit 8); tool, agent, crew, draft,
  per-call and transfer-mode refusals are invalid (exit 5). Human error
  output labels only `c_` ids as call IDs.
- REST call safety: handle closed stdout, preserve unknown outcomes and
  idempotency keys on output failures, and stop retries when output fails.
  REST endpoints require HTTPS except on loopback; authentication and call
  termination responses are validated.
- `call get`, `call end` and `call transfer` refuse call ids not in the form
  the API prints (`c_` and a positive integer without leading zeros), and
  `--idempotency-key` refuses keys the API rejects (empty, over 255 bytes, a
  comma) or that cannot be sent (control characters), with a usage error
  (exit 2) before any request.

- Added REST-backed `agent list` and `crew list`, and portal-agent or crew
  calls via `call create --agent|--crew` with start variables. Create returns
  when accepted unless `--wait` follows the call; waiting can request an end
  on timeout or interruption, but a failed request or lost confirmation means
  the call may still be active.
- Added `call get`, `call list`, and `call end` for account calls, including
  WebSocket calls. `call get` replaces `call summary`; summaries, transcripts,
  and credit can still be null immediately after a call ends.
- Added `call transfer <callId> --to <number>`: requests an immediate transfer
  of an answered call (inbound calls included) to a phone number. The result
  is the call at acceptance; the call stays `inProgress` while the transfer
  runs or after it fails, and a request sent while another transfer runs is
  accepted but dropped, so check it with `call get`. Each run sends a new
  idempotency key unless `--idempotency-key` is given; failures, Ctrl-C and
  output failures after acceptance report it. Undocumented 5xx responses are
  `transferOutcomeUnknown` (exit 8, not retryable). `callNotInProgress` (still
  dialing or being handed to a counselor) is retryable (exit 75).
- Extended `call batch` to place portal-agent and crew calls sequentially.
  Documented pre-dial temporary refusals are retried with a per-task REST
  idempotency key within that batch run; an uncertain create outcome or
  unfinished call stops the remaining batch. Restarting it generates new keys
  and can redial tasks. Interactive and handler calls continue to use the
  WebSocket gateway and do not receive REST idempotency protection.
- REST creates use a generated or supplied idempotency key. Stored responses
  are replayed for 24 hours, not indefinitely; if saving an accepted response
  fails, the same key can cause another call after the in-progress record
  expires. When an outcome is unknown, inspect call records before redialing.
- Authentication verification now uses the REST API. `--api-url` and
  `TELLO_API_URL` configure REST separately from the WebSocket `--url` and
  `TELLO_URL`; `doctor` checks both.
- JSON output includes `cli.status` for REST wait polling alongside existing
  gateway frames and batch events. REST errors use camelCase codes, and failed
  create requests can report the key in `data.idempotencyKey`.

## 0.1.0 (2026-10-01)

First release. Built on `github.com/tello-ai/tello-go` v0.2.4 (WS protocol `1.0`).

- `tello call create` places one call and blocks until it ends. Turns are
  answered from the terminal (`-i`: text, `/dtmf`, `/cancel`) or by a handler
  program run after `--` that speaks NDJSON over stdin/stdout using the
  protocol's own frames. The handler starts before any call is placed, so a
  handler that cannot start costs nothing. It runs in its own process group
  without `TELLO_API_KEY`, and writes to it never stall the call. Ctrl-C/SIGTERM
  and `--timeout` cancel the call and wait up to 10 s for the gateway to
  confirm; a cancel sent before `call.created` is repeated once the call exists.
- `tello call summary` fetches the summary and transcript of a completed call;
  gateway nulls stay null in JSON.
- `tello call batch` runs a task list sequentially, retrying only refusals
  that can succeed later and stopping on account-wide refusals.
- `tello auth login|status|logout`: the key comes from `TELLO_API_KEY`, the
  OS keychain, or a 0600 file when no keychain is available. It is verified
  before it is stored and never printed.
- `tello init` writes managed skill files for Claude Code and Codex;
  `tello guide coding-agent` prints the operating contract for agents;
  `tello doctor` checks version, key, URL, authentication and skill files;
  `tello version`.
- `--json` on every command: NDJSON on stdout ending with exactly one
  `cli.result` line. Exit codes separate usage, auth, refusal, validation,
  incomplete calls, connection, server, handler, temporary (75) and
  interrupted (130) outcomes.
- Distribution: GoReleaser archives for macOS, Linux and Windows on amd64 and
  arm64 with `checksums.txt`; npm `@tello-ai/cli` plus six platform packages
  (no install scripts); `install.sh` and `install.ps1` with checksum
  verification.
