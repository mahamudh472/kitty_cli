# Kitty CLI — Implementation Plan

## 1. Scope and Boundary

`kitty_cli` is a standalone Python package that talks to a running Project Kitty
backend over HTTP.

- **No imports from the backend.** No `app.*`, no SQLite, no `EventBus`, no
  `RunWorker`.
- **No embedded agent runtime.** All runs execute server-side; the CLI is just
  another subscriber, like the React UI.
- **No code generation from OpenAPI.** A small hand-written client is simpler,
  especially for SSE.
- **The backend stays unchanged for v1.** The CLI creates a conversation, then
  creates a run.

The only contract between the two repositories is the HTTP API plus the
`/health` version field.

## 2. API Surface the CLI Targets

The base URL is an origin such as `http://localhost:8000`; the client appends
`/api`. If the user passes a URL ending in `/api`, normalize it.

| Area | Endpoints |
|---|---|
| Health | `GET /health` (no auth, no `/api`) |
| Conversations | `GET/POST /api/conversations`, `GET/DELETE /api/conversations/{id}` |
| Runs | `POST/GET /api/runs`, `GET /api/runs/{id}`, `GET /api/runs/{id}/events?after=`, `POST /api/runs/{id}/cancel`, `POST /api/runs/{id}/approve`, `POST /api/runs/{id}/resume` |
| Tools | `GET /api/runs/tools/available` |
| Artifacts | `GET /api/runs/artifacts/{id}` |
| Memory | `GET/POST /api/memory`, `DELETE /api/memory/{id}` |
| Chat | `POST /api/chat`, `POST /api/chat/stream` |

Auth: when a token is configured, send `Authorization: Bearer <token>` on every
`/api` request. The backend only enforces it on `/api`, not `/health`.

Two contract details the CLI must respect:

1. `POST /api/runs` requires `conversation_id`. The CLI must create a
   conversation first when `--new` is used.
2. `POST /api/runs` with `goal` appends the user message and auto-titles a
   conversation named `New Chat`. So the CLI should create conversations with
   the default title and let the server title them.

## 3. Repository Layout

```
kitty_cli/
├── pyproject.toml
├── README.md
├── CHANGELOG.md
├── .gitignore
├── .python-version
├── src/kitty_cli/
│   ├── __init__.py          # __version__
│   ├── __main__.py          # python -m kitty_cli
│   ├── app.py               # Typer app, global options, command registration
│   ├── config.py            # flags > env > config file > defaults
│   ├── client.py            # KittyClient: all HTTP calls
│   ├── models.py            # dataclasses for Run, Approval, Event, etc.
│   ├── sse.py               # SSE parser + reconnect logic
│   ├── errors.py            # APIError, Unreachable, exit-code mapping
│   ├── output.py            # Console factory, JSON mode, exit codes
│   ├── render.py            # event renderers and tables
│   ├── approvals.py         # policy handling and interactive prompt
│   ├── commands/
│   │   ├── __init__.py
│   │   ├── runs.py          # run / watch / runs ...
│   │   ├── conversations.py
│   │   ├── memory.py
│   │   ├── tools.py
│   │   ├── artifacts.py
│   │   ├── config.py
│   │   └── health.py
│   └── chat/
│       ├── __init__.py
│       └── repl.py
└── tests/
    ├── conftest.py
    ├── test_sse.py
    ├── test_config.py
    ├── test_client.py
    ├── test_render.py
    ├── test_commands.py
    ├── test_chat.py
    └── test_integration.py   # opt-in, live server
```

## 4. Packaging and Tooling

Use a `src/` layout so tests import the installed package, not the working tree.

```toml
[project]
name = "kitty-cli"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = [
  "typer>=0.15",
  "rich>=13.9",
  "httpx>=0.27",
]

[project.scripts]
kk = "kitty_cli.app:main"
kitty-cli = "kitty_cli.app:main"
```

- **Do not name the primary script `kitty`.** `/usr/bin/kitty` exists on this
  machine, so the CLI would be shadowed or would shadow the terminal emulator.
  Use `kk`, with `kitty-cli` as a discoverable alias.
- Use `hatchling` as the build backend; it is the least configuration for a
  small package.
- Development with `uv` (already installed): `uv sync --all-extras`,
  `uv run kk health`.
- Installation with `uv tool install .` or `pipx install .`; the CLI gets its
  own environment and does not touch the backend's `.venv` or torch/CUDA stack.
- Dev dependencies: `pytest`, `pytest-asyncio`, `ruff`, `pyright`, `build`.
- Test Python 3.11–3.14 in CI; the system interpreter here is 3.14.

## 5. Configuration

Resolution order: **flags > environment > config file > defaults**.

| Setting | Flag | Environment | Default |
|---|---|---|---|
| API URL | `--api-url` | `KITTY_API_URL` | `http://localhost:8000` |
| Token | `--token` | `KITTY_API_TOKEN`, fallback `API_AUTH_TOKEN` | empty |
| Default mode | `--mode` | `KITTY_MODE` | `agent` |
| Default policy | `--policy` | `KITTY_POLICY` | `ask` |
| Color | `--no-color` | `NO_COLOR` | auto |

Config file: `$XDG_CONFIG_HOME/kitty-cli/config.toml` (fallback
`~/.config/kitty-cli/config.toml`), written with mode `0600`.

```toml
api_url = "http://localhost:8000"
token = "..."
default_mode = "agent"
default_policy = "ask"
```

Commands: `kk config path`, `kk config get KEY`, `kk config set KEY VALUE`,
`kk config list` (redacts the token). Prefer env/config over `--token`, which
leaks into shell history and process listings; warn when `--token` is used.

## 6. Client Layer

`KittyClient` is an async wrapper around `httpx.AsyncClient`:

- Base URL normalization, bearer auth, `User-Agent: kitty-cli/<version>`.
- Typed methods for every endpoint in section 2.
- `health()` used as a preflight check before streaming commands.
- Timeouts: connect 5s, normal reads 30s, SSE reads 45s. The server sends
  `: keep-alive` every 15s, so 45s detects a dead stream without hanging
  forever.
- Errors: `APIError(status, detail)`, `ServerUnreachable`, `AuthError`. Map 401
  to a hint about `kk config set token`, 404 to "run/conversation not found",
  409 to "already decided/finished".
- **Retries:** only idempotent GETs. Never retry `POST /api/runs`; a retry
  could create a duplicate run.

## 7. SSE and Streaming

### Run events

Implement one async generator over `response.aiter_lines()`:

- Parse `id:`, `event:`, `data:`, blank-line terminator.
- Join multi-line `data` with `\n`; ignore `: comment` lines.
- Parse the `data` JSON into an event dict; the server includes `seq`, `type`,
  `payload`, `created_at`.
- Yield events; stop on `run.completed`, `run.failed`, `run.cancelled`.

Reconnect on network failure with exponential backoff (0.5s → 8s, jitter,
capped attempts). Reconnect with both `after=<last_seq>` and
`Last-Event-ID: <last_seq>`; the server supports both and replays persisted
events from SQLite, so no events are lost.

### Chat stream

`POST /api/chat/stream` is a different shape: frames are only
`data: {"chunk": "...", "done": false}` with no `id` or `event`, and it is
**not resumable**. Use a separate parser that yields decoded dicts and does not
reconnect. Document that durable work belongs in agent mode.

## 8. Event Rendering

Payload keys from the backend:

| Event | Payload | CLI behavior |
|---|---|---|
| `run.queued` | `goal`, optional `resumed` | status line |
| `run.started` / `run.resumed` | `goal`, `status` | status line |
| `step.started` | `step_id`, `seq`, `kind` | spinner / step label |
| `assistant.delta` | `text`, `step_id` | stream inline, `markup=False` |
| `assistant.message` | `message_id`, `content`, `hidden`, optional `tool_calls` | skip if `hidden=true`; final Markdown if not already streamed |
| `tool.call` | `step_id`, `seq`, `tool_call_id`, `name`, `arguments`, `risk`, `requires_approval` | panel with risk color and pretty JSON |
| `approval.required` | `approval_id`, `step_id`, `tool_name`, `arguments`, `risk` | panel + prompt |
| `approval.resolved` | `approval_id`, `decision`, `tool_name`, optional `note` | one-line confirmation |
| `tool.result` | `step_id`, `tool_call_id`, `name`, `ok`, `summary`, `artifact_id`, `output_preview` | summary line; artifact hint |
| `usage.updated` | `prompt_tokens`, `completion_tokens`, `cost_usd` | footer/status; suppress unless verbose |
| `memory.saved` | `text` | dim one-liner |
| `run.completed` | `content`, `message_id` | final summary; do not reprint content |
| `run.failed` | `error` | red panel |
| `run.cancelled` | `reason` | yellow line |

Key rendering rules:

- **Dedupe.** Accumulate `assistant.delta` text for the current turn. At
  `assistant.message` with `hidden=false`, compare the accumulated text to
  `content`; if they match, just emit a newline, otherwise render Markdown.
  This avoids double output while preserving live streaming.
- **Never render `hidden=true`.** Those are tool-call preambles.
- **Risk colors:** read = green, write = yellow, dangerous = red. `run_shell`
  commands are shown prominently.
- **Final summary:** after the terminal event, `GET /api/runs/{id}` once and
  render status, duration, step count, tokens, and cost. The terminal events do
  not include totals.
- **JSON mode:** `--json` writes one server event per line to stdout and keeps
  human messages on stderr, so `kk run --json ... | jq` works. Emit a leading
  `{"type":"cli.run_created","run":{...}}` line so scripts capture the run id.

## 9. Command Surface

```
kk [--api-url URL] [--token TOKEN] [--no-color] [--json] <command>

kk health
kk version
kk config path|get|set|list

kk chat [--conversation ID | --new] [--mode agent|chat] [--policy ask|allow|deny]

kk run "goal" [--conversation ID | --new] [--model M]
              [--policy ask|allow|deny]
              [--max-steps N] [--max-cost USD] [--max-wall SECONDS]
              [--detach] [--cancel-on-exit] [--json]
kk watch RUN_ID [--after N] [--policy ...] [--json]

kk runs list [--status active|queued|running|waiting_approval|paused|completed|failed|cancelled]
             [--conversation ID] [--limit N]
kk runs show RUN_ID [--steps] [--approvals] [--json]
kk runs cancel RUN_ID
kk runs approve RUN_ID [APPROVAL_ID] [--deny] [--note "..."]
kk runs resume RUN_ID [--watch]

kk conversations list
kk conversations new [--title "..."]
kk conversations show ID
kk conversations delete ID [--yes]

kk memory search "query" [-k N]
kk memory list [-k N]
kk memory add "text" [--type semantic|episodic] [--confidence F]
kk memory delete ID [--yes]

kk tools
kk artifacts download ID [-o PATH]
kk artifacts list RUN_ID
```

Notes:

- `runs approve` auto-detects the pending approval from `GET /api/runs/{id}`
  when `APPROVAL_ID` is omitted.
- `artifacts list` has no dedicated endpoint; scan the run's steps for
  `artifact_id` values.
- `conversations delete` and `memory delete` prompt unless `--yes`.

## 10. `run` / `watch` Behavior and Exit Codes

`kk run` flow:

1. Preflight `GET /health`; fail clearly if the server is unreachable.
2. Resolve conversation: reuse `--conversation`, or create `New Chat`.
3. `POST /api/runs` with `{conversation_id, goal, model?, budget?}`.
4. Stream and render; handle approvals according to `--policy`.
5. On terminal event, fetch the run snapshot and print the summary.

Approval policy:

- `ask` (default): render the panel, prompt `approve / deny / view`; empty
  input denies. Prompt in `asyncio.to_thread` so the reader task keeps draining
  the stream.
- `allow`: approve automatically with a visible notice.
- `deny`: deny automatically with a note.

Dedupe approvals by `approval_id`, and check `pending_approval` before
prompting. This handles replayed events after reconnect and approvals granted
from the web UI.

Interrupts:

- Default `Ctrl-C` during a run **detaches**: print
  `Run <id> continues — kk watch <id>` and return. This matches the durable-run
  model.
- `--cancel-on-exit` cancels the run and exits `130`.
- A second `Ctrl-C` at the prompt exits.

Exit codes:

| Code | Meaning |
|---|---|
| 0 | completed |
| 1 | run failed |
| 2 | usage/config error |
| 3 | server unreachable or HTTP error |
| 4 | authentication failure |
| 5 | run cancelled |
| 130 | interrupted |

In non-interactive contexts (stdin not a TTY), `ask` should fail with a hint to
use `--policy allow|deny` or `kk runs approve`, never hang.

## 11. Chat REPL

`kk chat` startup: create or attach to a conversation, print a header with API
URL, model (from `/health`), conversation id/title, mode, and policy.

- **Agent mode (default):** each line creates a run in the current conversation
  and streams it. `Ctrl-C` detaches; `/attach <run_id>` re-subscribes.
- **Chat mode:** each line uses `POST /api/chat/stream` for fast turns; chunks
  are printed as they arrive. No resume.
- Append-only output, no full-screen `Live`. This preserves scrollback and
  avoids conflicts with approval prompts.
- Slash commands:

```
/help
/new
/conversation <id>
/mode agent|chat
/policy ask|allow|deny
/runs
/attach <run_id>
/cancel
/history
/clear
/health
/quit
```

- Optional readline history at `~/.local/state/kitty-cli/history` when stdin is
  a TTY.
- `kk chat` with non-TTY stdin should exit with a hint to use `kk run`.

## 12. Testing

No backend imports anywhere in the test suite.

- **SSE parser:** frames split across chunks, multi-line `data`,
  `: keep-alive`, CRLF, reconnect with `Last-Event-ID`, terminal events.
- **Client:** `httpx.MockTransport` handlers for each endpoint; error mapping
  for 401/404/409/500 and connection failures; verify run creation is never
  retried.
- **Config:** XDG temp directory, precedence order, `0600` permissions, token
  redaction.
- **Rendering:** fixed-width `Console(file=StringIO, no_color=True)`, synthetic
  events for every row of the table, hidden-message suppression, delta/final
  dedupe.
- **Approvals:** `ask`/`allow`/`deny` policies with a monkeypatched prompt;
  verify the stream stays open.
- **Commands:** `typer.testing.CliRunner` with the client factory patched. Keep
  Typer callbacks sync and delegate to async implementations so `CliRunner`
  stays simple.
- **Contract test (opt-in):** fetch `/openapi.json` from a live server and
  assert the required paths exist. This catches API drift without importing
  backend code.
- **Integration (opt-in, `@pytest.mark.integration`):** `KITTY_TEST_API_URL`
  for health, conversation CRUD, memory, tools; full run E2E is a documented
  manual test against a real backend.

Manual matrix: start backend, `kk health`, `kk run "..."` with approval, approve
from the web UI while `kk watch` is attached, detach/reattach, cancel, resume,
and a shell tool denial.

## 13. CI and Release

- `ruff check` + `ruff format --check`.
- `pyright`.
- `pytest` on Python 3.11–3.14.
- Build sdist/wheel; install the wheel in a clean venv and run `kk --version`.
- Tag `v0.1.0` after the manual matrix passes.

## 14. Milestones

| Milestone | Deliverable | Acceptance |
|---|---|---|
| M0 | Scaffold, `pyproject.toml`, `kk --version`, `kk health`, config | Runs against a live backend |
| M1 | Client, errors, SSE parser, `kk watch` | Attaches to an existing run and replays from `--after` |
| M2 | `kk run`, approvals, policies, exit codes, `--json` | Full run with approve/deny, detach, cancel |
| M3 | `runs`, `conversations`, `memory`, `tools`, `artifacts` | All management commands work |
| M4 | Chat REPL, slash commands, detach/attach | Interactive agent and chat modes |
| M5 | README, CI, packaging, 0.1.0 | Installable with `uv tool install .` |

## 15. Risks and Mitigations

| Risk | Mitigation |
|---|---|
| Script name collides with the `kitty` terminal | Primary script `kk`, alias `kitty-cli` |
| API drift between repos | Contract test against `/openapi.json`; warn on major `/health` version mismatch |
| Duplicate assistant output | Delta accumulator + final-message comparison |
| Duplicate runs from retries | Never retry `POST /api/runs` |
| Approval races / replayed events | Dedupe by `approval_id`; check `pending_approval` |
| Chat stream is not resumable | Document; use agent mode for durable work |
| Token leakage | Env/config with `0600`, redact in `config list`, warn on `--token` |
| Backend not running | Preflight `/health` with a clear start-up hint |
| Huge tool output | Show summary + artifact id; full output via `kk artifacts download` |
| Non-TTY hangs on approval | Fail fast with policy hint |

## 16. Out of Scope for v1

- Full-screen Textual TUI.
- `prompt_toolkit` completion and multi-line editing.
- Multiple server profiles.
- Offline cache or local run history.
- Backend changes, websockets, or a second worker.
- Windows-specific testing.

## 17. Open Decisions

1. **Command name.** Recommended `kk` (plus `kitty-cli`) because `/usr/bin/kitty`
   is already installed. Alternative: keep `pkitty` for continuity with the
   backend's old plan.
2. **v1 scope.** Chat mode is included because the endpoint exists and is cheap,
   but it can be deferred so agent-only ships first.
3. **Config.** TOML file + env + flags (recommended), or env/flags only.
4. **Backend plan cleanup.** Retire `kitty/CLI_PLAN.md` once this plan is
   adopted, so there is a single source of truth.
