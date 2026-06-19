# Memory System

DeerFlow builds a persistent, LLM-powered memory of your profile, preferences, and accumulated knowledge across sessions — stored locally, under your control.

Source: `backend/packages/harness/deerflow/agents/memory/`.

## How it works

```
MemoryMiddleware (filter user + final AI msgs, capture user_id)
        │
        ▼
   queue.py  (debounce 30s, per-thread dedup)
        │
        ▼
  updater.py (LLM extracts context + facts, atomic write, dedup)
        │
        ▼
  storage.py (per-user JSON, mtime cache invalidation)
        │
        ▼
 next turn: top facts + context injected into <memory> in system prompt
```

1. **`MemoryMiddleware`** filters messages (user inputs + final AI responses), captures `user_id` via `get_effective_user_id()`, and queues the conversation.
2. **Queue** debounces (`debounce_seconds`, default 30) and deduplicates per thread. It captures `user_id` at enqueue time so it survives the `threading.Timer` boundary (the contextvar isn't available on timer threads).
3. **Updater** invokes an LLM to extract context updates and discrete facts, deduplicates by whitespace-normalized content, and writes atomically (temp file + rename) with cache invalidation.
4. **Injection** — the next interaction injects the top facts + context into `<memory>` tags in the system prompt.

## Data structure

Stored at `{base_dir}/users/{user_id}/memory.json`:

- **User Context**: `workContext`, `personalContext`, `topOfMind` (1–3 sentence summaries)
- **History**: `recentMonths`, `earlierContext`, `longTermBackground`
- **Facts**: discrete facts with `id`, `content`, `category` (preference/knowledge/context/behavior/goal), `confidence` (0–1), `createdAt`, `source`

## Per-user isolation

- Default memory: `{base_dir}/users/{user_id}/memory.json`
- Per-agent per-user memory: `{base_dir}/users/{user_id}/agents/{agent_name}/memory.json`
- Custom agent definitions (`SOUL.md` + `config.yaml`) are also per-user; the legacy shared layout `{base_dir}/agents/{agent_name}/` remains a read-only fallback.
- An **absolute** `storage_path` in config opts out of per-user isolation.
- Cache is keyed by `(user_id, agent_name)`.

### Migrating legacy data

```bash
PYTHONPATH=. python scripts/migrate_user_isolation.py
# --dry-run            preview changes
# --user-id USER_ID    assign unowned legacy data (defaults to "default")
```

## Token counting

The injection budget (`max_injection_tokens`, default 2000) is enforced by `_count_tokens`:

- `tiktoken` mode (default) — accurate, but **may download BPE data from a public endpoint on first use**, which can block for a long time in network-restricted environments (issues #3402/#3429). Failed loads are cached with a 600s cooldown so callers fall back to char estimation instead of re-triggering the download; in-flight loads use a LOADING sentinel.
- `char` mode — set `memory.token_counting: char` for a network-free, CJK-aware char estimate that never touches tiktoken.

## Configuration (`config.yaml` → `memory`)

| Key | Default | Purpose |
|-----|---------|---------|
| `enabled` / `injection_enabled` | — | Master switches |
| `storage_path` | per-user | Path to memory.json (absolute opts out of isolation) |
| `debounce_seconds` | 30 | Wait before processing |
| `model_name` | null | LLM for updates (null = default model) |
| `max_facts` | 100 | Max stored facts |
| `fact_confidence_threshold` | 0.7 | Min confidence to store |
| `max_injection_tokens` | 2000 | Prompt-injection budget |
| `token_counting` | `tiktoken` | `tiktoken` or `char` |

## Reviewing & testing locally

```bash
python scripts/load_memory_sample.py   # load sample data into local runtime memory
```

Then open **Settings → Memory** in the UI. See [`backend/docs/MEMORY_SETTINGS_REVIEW.md`](../backend/docs/MEMORY_SETTINGS_REVIEW.md) for the shortest review flow, and [`backend/docs/MEMORY_IMPROVEMENTS.md`](../backend/docs/MEMORY_IMPROVEMENTS.md) for design details.

## API

| Endpoint | Purpose |
|----------|---------|
| `GET /api/memory` | Memory data |
| `POST /api/memory/reload` | Force reload |
| `GET /api/memory/config` | Configuration |
| `GET /api/memory/status` | Combined config + data |
