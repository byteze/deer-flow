# Sub-Agents & Sandbox

Two subsystems give DeerFlow the ability to *do* things rather than just talk: the **sandbox** (its own computer) and **sub-agents** (many hands).

## Sandbox & File System

Each task gets a per-thread isolated execution environment with a full filesystem view.

### Virtual paths

The agent always sees the same virtual paths, regardless of provider:

```
/mnt/user-data/
├── uploads/      ← your files
├── workspace/    ← the agent's working directory
└── outputs/      ← final deliverables

/mnt/skills/      ← skills (public + custom)
/mnt/acp-workspace/  ← ACP agent workspace (read-only to lead agent)
```

These map to physical host directories under the user's isolation scope:

```
backend/.deer-flow/users/{user_id}/threads/{thread_id}/user-data/{workspace,uploads,outputs}
deer-flow/skills/
```

`user_id` is resolved via `get_effective_user_id()`, falling back to `"default"` in no-auth mode.

### Providers

| Provider | Isolation | Notes |
|----------|-----------|-------|
| `LocalSandboxProvider` | Per-thread host directories | File tools map to `/mnt/user-data/...`; **host `bash` disabled by default** (not a secure isolation boundary). Per-thread sandboxes held in an LRU cache (default 256). |
| `AioSandboxProvider` (community) | Docker containers | Isolated shell + volume-mounted virtual paths. Validates active-cache/warm-pool containers on acquire; drops definitively-dead entries so a thread can re-provision. Health-check failures are treated as *unknown*, not dead. |

Async runtime paths use async sandbox lifecycle hooks (`acquire_async`) so creation, discovery, cross-process locking, readiness polling, and release stay off the event loop.

Sandbox detection: `is_local_sandbox()` accepts both `local` (legacy/no-thread) and `local:{thread_id}` (per-thread) ids.

### Sandbox tools

`bash`, `ls`, `read_file`, `write_file`, `str_replace` — see [Skills & Tools](Skills-and-Tools#1-sandbox-tools). `str_replace` serializes read-modify-write per `(sandbox.id, path)` so isolated sandboxes keep concurrency even when virtual paths match.

### Choosing a mode

DeerFlow supports three execution modes:

- **Local Execution** — runs sandbox code directly on the host.
- **Docker Execution** — runs in isolated Docker containers (`AioSandboxProvider`).
- **Docker Execution with Kubernetes** — runs in K8s pods via the provisioner service.

For Docker dev, `make docker-start` starts `provisioner` **only** when `config.yaml` uses provisioner mode (`sandbox.use: deerflow.community.aio_sandbox:AioSandboxProvider` with `provisioner_url`). Configure in [`backend/docs/CONFIGURATION.md#sandbox`](../backend/docs/CONFIGURATION.md#sandbox).

> ⚠️ Re-enable host `bash` only for fully trusted local workflows. See [Deployment → Security](Deployment#security-notice).

## Sub-Agent System

The lead agent delegates complex work to sub-agents that run concurrently in the background.

### Built-in agents

| Agent | Toolset |
|-------|---------|
| `general-purpose` | All tools except `task` |
| `bash` | Command specialist (exposed only when shell access is available) |

### Execution model

- **Concurrency**: `MAX_CONCURRENT_SUBAGENTS = 3`, enforced by `SubagentLimitMiddleware` (truncates excess `task` calls in `after_model`).
- **Pools**: a dual thread pool — `_scheduler_pool` (3 workers) + `_execution_pool` (3 workers).
- **Timeout**: `subagents.timeout_seconds = 1800` (30 min) default; built-in `general-purpose` `max_turns = 150` so deep-research subtasks don't hit `GraphRecursionError`.
- **Checkpointer isolation**: sub-agent graphs compile with `checkpointer=False` (one-shot, never resume).

### Flow

```
agent calls task() → SubagentExecutor → background thread → poll every 5s → SSE events → result
```

Events: `task_started`, `task_running`, `task_completed` / `task_failed` / `task_timed_out`.

### Context & tracing

- Each `task` run gets a fresh `ThreadState`, so context and tool promotion are isolated per run.
- When token tracking is enabled, completed sub-agent usage is attributed back to the dispatching step.
- Sub-agent traces group under the parent thread's session (parent `thread_id` → `langfuse_session_id`, `subagent:<name>` trace name). See [Observability & Tracing](Observability-and-Tracing).
- If `tool_search.enabled`, sub-agents withhold full MCP schemas until promotion, same as the lead agent.

### Enabling

Set `subagents.enabled` in `config.yaml` and pass `subagent_enabled: true` in `config.configurable` at runtime (the frontend "ultra" mode does this). See [`backend/docs/task_tool_improvements.md`](../backend/docs/task_tool_improvements.md).
