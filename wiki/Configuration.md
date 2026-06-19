# Configuration

DeerFlow is configured through two files in the **project root** plus environment variables in `.env`.

| File | Purpose |
|------|---------|
| `config.yaml` | Models, tools, sandbox, skills, memory, summarization, channels, etc. |
| `extensions_config.json` | MCP servers and per-skill enabled state |
| `.env` | Secrets (API keys, tokens, tracing credentials) |

The fastest way to generate these is the wizard: `make setup`. For the full reference template, `make config` copies `config.example.yaml`. Verify anytime with `make doctor`.

## `config.yaml`

### Resolution order

1. Explicit `config_path` argument
2. `DEER_FLOW_CONFIG_PATH` environment variable
3. `config.yaml` in the current directory (`backend/`)
4. `config.yaml` in the parent directory (**project root — recommended**)

Values starting with `$` resolve as environment variables (e.g. `api_key: $OPENAI_API_KEY`).

### Key sections

| Section | Purpose |
|---------|---------|
| `models[]` | LLM configs: `use` class path, `model`, `api_key`, `supports_thinking`, `supports_vision`, provider-specific fields |
| `tools[]` | Tool configs: `use` variable path and `group` |
| `tool_groups[]` | Logical tool groupings |
| `sandbox.use` | Sandbox provider class path |
| `skills.path` / `skills.container_path` | Host and container paths to the skills directory |
| `title` | Auto-title generation (enabled, max_words, max_chars, prompt) |
| `summarization` | Context summarization (trigger conditions, keep policy) |
| `subagents` | Sub-agent system (`enabled`, `timeout_seconds`) |
| `memory` | Memory system (see [Memory System](Memory-System)) |
| `guardrails` | Pre-tool-call authorization (see [Skills & Tools](Skills-and-Tools)) |
| `channels` / `channel_connections` | IM integrations (see [IM Channels](IM-Channels)) |

### Config versioning & hot-reload

- `config.example.yaml` carries a `config_version` field (currently **14**). On startup, `AppConfig.from_file()` warns if your version is outdated. Run `make config-upgrade` to auto-merge missing fields.
- `get_app_config()` caches the parsed config but **reloads automatically** when the file's mtime increases — so per-run fields (`models[*].max_tokens`, `summarization.*`, `title.*`, `memory.*`, `subagents.*`, `tools[*]`, system prompt) pick up edits on the next message without a restart.
- **Restart-required (startup-only) fields**: `database`, `checkpointer`, `run_events`, `stream_bridge`, `sandbox`, `log_level`, `channels`, `channel_connections`. The authoritative list lives in `config/reload_boundary.py::STARTUP_ONLY_FIELDS` and is mirrored by a `startup-only:` prefix on each field's description.

## Model configuration

DeerFlow is model-agnostic — anything with an OpenAI-compatible API works. `models[*].use` references a provider class by module path; a missing module returns an actionable install hint (e.g. `uv add langchain-google-genai`).

```yaml
models:
  - name: gpt-4o
    display_name: GPT-4o
    use: langchain_openai:ChatOpenAI
    model: gpt-4o
    api_key: $OPENAI_API_KEY
    supports_vision: true

  - name: openrouter-gemini-2.5-flash
    display_name: Gemini 2.5 Flash (OpenRouter)
    use: langchain_openai:ChatOpenAI
    model: google/gemini-2.5-flash-preview
    api_key: $OPENROUTER_API_KEY
    base_url: https://openrouter.ai/api/v1

  - name: gpt-5-responses
    display_name: GPT-5 (Responses API)
    use: langchain_openai:ChatOpenAI
    model: gpt-5
    api_key: $OPENAI_API_KEY
    use_responses_api: true
    output_version: responses/v1

  - name: qwen3-32b-vllm
    display_name: Qwen3 32B (vLLM)
    use: deerflow.models.vllm_provider:VllmChatModel
    model: Qwen/Qwen3-32B
    api_key: $VLLM_API_KEY
    base_url: http://localhost:8000/v1
    supports_thinking: true
    when_thinking_enabled:
      extra_body:
        chat_template_kwargs:
          enable_thinking: true
```

### Provider notes

- **OpenAI-compatible gateways** (OpenRouter, etc.): use `langchain_openai:ChatOpenAI` + `base_url`. Point `api_key` at the right env var.
- **OpenAI Responses API**: keep `langchain_openai:ChatOpenAI`, add `use_responses_api: true` and `output_version: responses/v1`.
- **vLLM 0.19.0**: use `deerflow.models.vllm_provider:VllmChatModel`. For Qwen-style reasoning models, toggle thinking via `when_thinking_enabled.extra_body.chat_template_kwargs.enable_thinking` (legacy `thinking` configs are normalized automatically). May require `--reasoning-parser` on the server.
- **CLI-backed providers**:

  ```yaml
  models:
    - name: gpt-5.4
      use: deerflow.models.openai_codex_provider:CodexChatModel   # reads ~/.codex/auth.json
      model: gpt-5.4
      supports_thinking: true
      supports_reasoning_effort: true

    - name: claude-sonnet-4.6
      use: deerflow.models.claude_provider:ClaudeChatModel        # Claude Code OAuth
      model: claude-sonnet-4-6
      max_tokens: 4096
      supports_thinking: true
  ```

  Claude Code accepts `CLAUDE_CODE_OAUTH_TOKEN`, `ANTHROPIC_AUTH_TOKEN`, `CLAUDE_CODE_CREDENTIALS_PATH`, or `~/.claude/.credentials.json`. On macOS, export explicitly with `eval "$(python3 scripts/export_claude_code_oauth.py --print-export)"`.

### Recommended model capabilities

DeerFlow performs best with models that have: **long context** (100k+ tokens), **reasoning capabilities**, **multimodal input**, and **strong tool-use**.

## `extensions_config.json`

MCP servers and skill states live together. Same resolution order, but with `DEER_FLOW_EXTENSIONS_CONFIG_PATH`.

```json
{
  "mcpServers": {
    "github": {
      "enabled": true,
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {"GITHUB_TOKEN": "$GITHUB_TOKEN"}
    },
    "secure-http": {
      "enabled": true,
      "type": "http",
      "url": "https://api.example.com/mcp",
      "oauth": {
        "enabled": true,
        "token_url": "https://auth.example.com/oauth/token",
        "grant_type": "client_credentials",
        "client_id": "$MCP_OAUTH_CLIENT_ID",
        "client_secret": "$MCP_OAUTH_CLIENT_SECRET"
      }
    }
  },
  "skills": {
    "pdf-processing": {"enabled": true}
  }
}
```

Both files can also be modified at runtime via Gateway API endpoints or the [Embedded Python Client](Embedded-Python-Client).

## Environment variables

| Variable | Purpose |
|----------|---------|
| `DEER_FLOW_CONFIG_PATH` | Override `config.yaml` location |
| `DEER_FLOW_EXTENSIONS_CONFIG_PATH` | Override `extensions_config.json` location |
| `DEER_FLOW_PROJECT_ROOT` | Define the project root explicitly |
| `DEER_FLOW_HOME` | Move runtime state (default `.deer-flow` under project root) |
| `DEER_FLOW_SKILLS_PATH` | Move the skills directory (default `skills/`) |
| `DEER_FLOW_ENV` / `ENVIRONMENT` | Tag traces by deployment environment |
| `GATEWAY_CORS_ORIGINS` | Comma-separated allowlist for split-origin browser clients |
| `GATEWAY_WORKERS` | Gateway worker count (**keep at 1** — see [Architecture](Architecture)) |
| `GATEWAY_ENABLE_DOCS` | Set `false` to disable `/docs`, `/redoc`, `/openapi.json` in prod |
| Model keys | `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `DEEPSEEK_API_KEY`, … |
| Tool keys | `TAVILY_API_KEY`, `GITHUB_TOKEN`, … |

## More

- Full reference: [`config.example.yaml`](../config.example.yaml)
- Backend config guide: [`backend/docs/CONFIGURATION.md`](../backend/docs/CONFIGURATION.md)
- Sandbox configuration: [Sub-Agents & Sandbox](Sub-Agents-and-Sandbox)
