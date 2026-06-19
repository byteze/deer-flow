# Embedded Python Client

DeerFlow can be used as an embedded Python library — no HTTP services required. `DeerFlowClient` gives direct, in-process access to all agent and Gateway capabilities, returning the **same response schemas** as the HTTP Gateway API.

Source: `backend/packages/harness/deerflow/client.py`.

## Why it exists

`DeerFlowClient` imports the same `deerflow` modules the Gateway uses and shares the same config files and data directories — no FastAPI dependency. Because every dict-returning method is validated against the Gateway's Pydantic response models in CI (`TestGatewayConformance`), consumer code works identically in HTTP and embedded modes.

## Quick example

```python
from deerflow.client import DeerFlowClient

client = DeerFlowClient()

# Chat (synchronous — accumulates streaming deltas, returns final AI text)
response = client.chat("Analyze this paper for me", thread_id="my-thread")

# Streaming (LangGraph SSE protocol)
for event in client.stream("hello"):
    if event.type == "messages-tuple" and event.data.get("type") == "ai":
        print(event.data["content"])

# Configuration & management — Gateway-aligned dicts
models = client.list_models()        # {"models": [...]}
skills = client.list_skills()        # {"skills": [...]}
client.update_skill("web-search", enabled=True)
client.upload_files("thread-1", ["./report.pdf"])  # {"success": True, "files": [...]}
```

## Streaming semantics

`stream(message, thread_id)` subscribes to LangGraph `stream_mode=["values", "messages", "custom"]` and yields `StreamEvent`s:

| Event type | Meaning |
|------------|---------|
| `values` | Full state snapshot (title, messages, artifacts). AI text already delivered via `messages` is **not** re-synthesized (avoids duplicates). |
| `messages-tuple` | Per-chunk update. AI text is a **delta** — concat per `id` to rebuild. Tool calls/results emitted once each. |
| `custom` | Forwarded from `StreamWriter`. |
| `end` | Stream finished; carries cumulative `usage` counted once per message id. |

The agent is created lazily via `create_agent()` + `build_middlewares()` (same as `make_lead_agent`). Pass a `checkpointer` for state persistence across turns; call `reset_agent()` to force recreation (e.g. after memory or skill changes).

See [`backend/docs/STREAMING.md`](../backend/docs/STREAMING.md) for the full design (why Gateway and DeerFlowClient are parallel paths, per-id dedup invariants, regression strategy).

## Gateway-equivalent methods

| Category | Methods | Return |
|----------|---------|--------|
| Models | `list_models()`, `get_model(name)` | `{"models": [...]}`, `{name, display_name, ...}` |
| MCP | `get_mcp_config()`, `update_mcp_config(servers)` | `{"mcp_servers": {...}}` |
| Skills | `list_skills()`, `get_skill(name)`, `update_skill(name, enabled)`, `install_skill(path)` | `{"skills": [...]}` |
| Memory | `get_memory()`, `reload_memory()`, `get_memory_config()`, `get_memory_status()` | dict |
| Uploads | `upload_files(thread_id, files)`, `list_uploads(thread_id)`, `delete_upload(thread_id, filename)` | `{"success": true, "files": [...]}` |
| Artifacts | `get_artifact(thread_id, path)` | `(bytes, mime_type)` |

### Differences from the HTTP Gateway

- `upload_files` accepts local `Path` objects (not HTTP `UploadFile`), rejects directory paths before copying, and reuses a single worker when document conversion runs inside an active event loop.
- `get_artifact` returns `(bytes, mime_type)` instead of an HTTP Response.
- `update_mcp_config()` and `update_skill()` automatically invalidate the cached agent.
- The Gateway-only thread cleanup route (`DELETE /api/threads/{id}`) has no `DeerFlowClient` equivalent yet.

## Conformance & tests

- `tests/test_client.py` — 77 unit tests, including `TestGatewayConformance`, which parses each client output through the matching Gateway Pydantic model so schema drift fails CI.
- `tests/test_client_live.py` — live integration tests (requires `config.yaml`).
