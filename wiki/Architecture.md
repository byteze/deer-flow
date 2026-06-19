# Architecture

DeerFlow is a full-stack system: a Next.js frontend, a FastAPI Gateway that embeds a LangGraph agent runtime, and an optional sandbox/provisioner layer — all fronted by a single nginx reverse proxy.

## High-level layout

```
                        ┌──────────────────────────────────────┐
                        │          Nginx (Port 2026)           │
                        │       Unified reverse proxy          │
                        └───────┬──────────────────┬───────────┘
                                │                  │
            /api/langgraph/*    │   /api/* (other) │   /  (non-API)
            rewritten to /api/* │                  │
                                ▼                  ▼
               ┌────────────────────────────┐   ┌──────────────────┐
               │      Gateway API (8001)     │   │  Frontend (3000) │
               │  FastAPI REST + agent       │   │  Next.js web UI  │
               │  runtime (LangGraph)        │   └──────────────────┘
               │                             │
               │  ┌───────────────────────┐  │
               │  │ Lead Agent            │  │
               │  │ Middleware · Tools ·  │  │
               │  │ Sub-agents · Memory   │  │
               │  └───────────────────────┘  │
               └────────────────────────────┘
```

### Ports

| Service | Port | Role |
|---------|------|------|
| Nginx | 2026 | Unified entry point |
| Gateway API | 8001 | REST API + embedded agent runtime; `GET /health` |
| Frontend | 3000 | Next.js web interface |
| Provisioner | 8002 | Optional — only when sandbox uses provisioner/Kubernetes mode |

### Request routing (via nginx)

- `/api/langgraph/*` → Gateway's LangGraph-compatible runtime (rewritten to native `/api/*`) — agent interactions, threads, streaming.
- `/api/*` (other) → Gateway REST API — models, MCP, skills, memory, artifacts, uploads, thread cleanup.
- `/` (non-API) → Frontend.

CORS is **same-origin by default** through nginx. Split-origin or port-forwarded browser clients must opt in with `GATEWAY_CORS_ORIGINS` (comma-separated exact origins); both `CORSMiddleware` and `CSRFMiddleware` read that variable so browser CORS and auth-origin checks stay aligned.

## Runtime model

`make dev`, Docker dev, and production **all** run the agent runtime inside the Gateway via `RunManager` + `run_agent()` + `StreamBridge` (`backend/packages/harness/deerflow/runtime/`).

> **Single-worker constraint.** The Gateway holds run state (RunManager and the stream bridge) in process, so production defaults to a single Gateway worker (`GATEWAY_WORKERS=1`). Without a shared cross-worker stream bridge (not yet available), raising the worker count breaks run cancellation, SSE reconnects, request de-duplication, and IM channels. Scale a single worker up with more CPU/RAM instead.

`backend/langgraph.json` registers `lead_agent` for LangGraph tooling/Studio compatibility but is **not** the default service entrypoint.

## The Harness / App split

The backend is split into two layers with a strict, one-directional dependency rule.

| Layer | Path | Import prefix | Contains |
|-------|------|---------------|----------|
| **Harness** | `backend/packages/harness/deerflow/` | `deerflow.*` | Publishable agent framework (`deerflow-harness`): agent orchestration, tools, sandbox, models, MCP, skills, config, memory, the embedded client |
| **App** | `backend/app/` | `app.*` | Unpublished application: FastAPI Gateway API and IM channel integrations |

**Dependency rule:** App imports Harness; Harness **never** imports App. This boundary is enforced in CI by `tests/test_harness_boundary.py`.

```python
# App → Harness (allowed)
from deerflow.config import get_app_config

# Harness → App (FORBIDDEN — fails CI)
# from app.gateway.routers.uploads import ...
```

## The Lead Agent

The single LangGraph agent (`lead_agent`) is the runtime entry point, created via `make_lead_agent(config)`. It combines:

- **Dynamic model selection** with thinking and vision support (`create_chat_model()`)
- A **middleware chain** for cross-cutting concerns
- A **tool system** (sandbox, MCP, community, built-in, subagent tools via `get_available_tools()`)
- **Sub-agent delegation** for parallel task execution
- A **system prompt** with skills injection, memory context, and working-directory guidance (`apply_prompt_template()`)

### ThreadState

`ThreadState` (`agents/thread_state.py`) extends LangGraph's `AgentState` with `sandbox`, `thread_data`, `title`, `artifacts`, `todos`, `uploaded_files`, `viewed_images`, and `promoted`. Custom reducers `merge_artifacts` (dedupe) and `merge_viewed_images` (merge/clear) keep state consistent across steps.

### Runtime configuration (`config.configurable`)

| Key | Effect |
|-----|--------|
| `thinking_enabled` | Enable the model's extended thinking |
| `model_name` | Select a specific LLM model |
| `is_plan_mode` | Enable the TodoList middleware |
| `subagent_enabled` | Enable the `task` delegation tool |

## Middleware chain

Middlewares execute in strict append order, each handling one concern. The chain is assembled in `agents/middlewares/tool_error_handling_middleware.py` (`build_lead_runtime_middlewares`) and `agents/lead_agent/agent.py` (`build_middlewares`).

| # | Middleware | Purpose |
|---|-----------|---------|
| 1 | **ThreadDataMiddleware** | Creates per-thread directories under the user's isolation scope; resolves `user_id` via `get_effective_user_id()` |
| 2 | **UploadsMiddleware** | Injects newly uploaded files into conversation context |
| 3 | **SandboxMiddleware** | Acquires sandbox, stores `sandbox_id` in state |
| 4 | **DanglingToolCallMiddleware** | Injects placeholder ToolMessages for tool_calls lacking responses (e.g. after interruption) |
| 5 | **LLMErrorHandlingMiddleware** | Normalizes provider/model invocation failures into recoverable errors |
| 6 | **GuardrailMiddleware** | Pre-tool-call authorization via a pluggable `GuardrailProvider` (optional) |
| 7 | **SandboxAuditMiddleware** | Audits sandboxed shell/file ops for security logging |
| 8 | **ToolErrorHandlingMiddleware** | Converts tool exceptions into error `ToolMessage`s so the run continues |
| 9 | **SkillActivationMiddleware** | Handles `/skill-name task` slash activation, injecting `SKILL.md` as hidden turn context |
| 10 | **SummarizationMiddleware** | Context reduction near token limits (optional) |
| 11 | **TodoListMiddleware** | Task tracking via `write_todos` (optional, plan mode) |
| 12 | **TokenUsageMiddleware** | Records token usage; attributes subagent usage back to the dispatching step (optional) |
| 13 | **TitleMiddleware** | Auto-generates the thread title after the first exchange |
| 14 | **MemoryMiddleware** | Queues conversations for async memory extraction |
| 15 | **ViewImageMiddleware** | Injects base64 image data for vision-capable models (conditional) |
| 16 | **DeferredToolFilterMiddleware** | Hides deferred (MCP) tool schemas until promotion via `tool_search` (optional) |
| 17 | **SubagentLimitMiddleware** | Enforces the max-concurrent-subagents limit (optional) |
| 18 | **LoopDetectionMiddleware** | Detects repeated tool-call loops and forces a final answer |
| 19 | **ClarificationMiddleware** | Intercepts `ask_clarification`, interrupts via `Command(goto=END)` (must be last) |

See [`backend/docs/middleware-execution-flow.md`](../backend/docs/middleware-execution-flow.md) for execution-flow details.

## Subsystems at a glance

| Subsystem | Page |
|-----------|------|
| Sandbox & filesystem | [Sub-Agents & Sandbox](Sub-Agents-and-Sandbox) |
| Sub-agent delegation | [Sub-Agents & Sandbox](Sub-Agents-and-Sandbox) |
| Skills & tools & MCP | [Skills & Tools](Skills-and-Tools) |
| Memory | [Memory System](Memory-System) |
| Tracing | [Observability & Tracing](Observability-and-Tracing) |
| Frontend | [Frontend](Frontend) |

## Reference docs

- [Backend Architecture](../backend/docs/ARCHITECTURE.md)
- [Backend README](../backend/README.md)
- [Backend CLAUDE.md](../backend/CLAUDE.md)
