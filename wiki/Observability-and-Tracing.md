# Observability & Tracing

DeerFlow has built-in support for **LangSmith** and **Langfuse**. Both can run simultaneously, reporting the same run data to both systems.

Source: `backend/packages/harness/deerflow/tracing/`.

## LangSmith

```bash
# .env
LANGSMITH_TRACING=true
LANGSMITH_ENDPOINT=https://api.smith.langchain.com
LANGSMITH_API_KEY=lsv2_pt_xxxxxxxxxxxxxxxx
LANGSMITH_PROJECT=xxx
```

When enabled, all LLM calls, agent runs, tool executions, and middleware processing are traced. Legacy `LANGCHAIN_TRACING_V2` / `LANGCHAIN_API_KEY` / `LANGCHAIN_PROJECT` / `LANGCHAIN_ENDPOINT` variables still work for backward compatibility; `LANGSMITH_*` take precedence when both are set.

## Langfuse

```bash
# .env
LANGFUSE_TRACING=true
LANGFUSE_PUBLIC_KEY=pk-lf-xxxxxxxxxxxxxxxx
LANGFUSE_SECRET_KEY=sk-lf-xxxxxxxxxxxxxxxx
LANGFUSE_BASE_URL=https://cloud.langfuse.com   # or your self-hosted URL
```

### Trace correlation fields

Every agent run is annotated with Langfuse's reserved trace attributes so the **Sessions** and **Users** pages light up automatically:

| Langfuse field | Source |
|----------------|--------|
| `langfuse_session_id` | LangGraph `thread_id` — groups every trace of one conversation |
| `langfuse_user_id` | `get_effective_user_id()` (`default` in no-auth mode) |
| `langfuse_trace_name` | assistant id (defaults to `lead-agent`); sub-agents use `subagent:<name>` |
| `langfuse_tags` | `env:<DEER_FLOW_ENV>` + `model:<model_name>` (omitted when unset) |

Set `DEER_FLOW_ENV` (or `ENVIRONMENT`) to tag traces by deployment environment.

## How the wiring works

Two layers in `tracing/`:

- **`factory.py::build_tracing_callbacks()`** — returns the LangChain `CallbackHandler` list for the providers enabled via env vars. Handlers are attached at the **graph invocation root** so a single run produces one trace with all node/LLM/tool calls as child spans. Standalone callers outside a graph (e.g. `MemoryUpdater`) fall back to model-level callback attachment via `create_chat_model`'s default `attach_tracing=True`.
- **`metadata.py::build_langfuse_trace_metadata()`** — builds the Langfuse-reserved attributes. The Langfuse v4 handler lifts these onto the root trace only when it sees `on_chain_start(parent_run_id=None)` — which is why callbacks must live at the graph root, not the model.

**Injection points**: both `runtime/runs/worker.py::run_agent` (gateway path) and `client.py::DeerFlowClient.stream` (embedded path) merge metadata into `config["metadata"]` before building the graph. `subagents/executor.py::_aexecute` does the same so sub-agent traces group under the parent thread's session. Caller-supplied keys win via `setdefault`, so external `session_id` overrides are preserved.

## Using both providers

If both are enabled, both callbacks are attached and the same model activity reports to both systems. If a provider is explicitly enabled but missing credentials, or its callback fails to initialize, DeerFlow **fails fast** when tracing initializes during model creation — the error names the offending provider.

## Docker

Tracing is **disabled by default** in Docker (`LANGSMITH_TRACING=false`). Set `LANGSMITH_TRACING=true` and/or `LANGFUSE_TRACING=true` with the required credentials in `.env` to enable it in containers.

## Tests

`tests/test_tracing_factory.py`, `tests/test_tracing_metadata.py`, `tests/test_worker_langfuse_metadata.py`, `tests/test_client_langfuse_metadata.py`, and `tests/test_subagent_executor.py::TestSubagentTracingWiring`.
