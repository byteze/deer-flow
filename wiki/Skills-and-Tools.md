# Skills & Tools

DeerFlow's extensibility rests on two pillars: **skills** (structured capability modules) and **tools** (callable functions, including MCP servers).

## Skills

### What a skill is

A skill is a directory containing a `SKILL.md` file with YAML frontmatter:

```yaml
---
name: data-analysis
description: Analyze tabular data and produce charts and findings.
license: ...
allowed-tools: [bash, read_file, write_file]
---
# Workflow, best practices, references...
```

Skills live under `deer-flow/skills/`:

```
skills/
├── public/     # committed, shipped with DeerFlow
└── custom/     # gitignored, yours (and installed .skill archives)
```

Inside the sandbox they appear at `/mnt/skills/{public,custom}/<skill>/SKILL.md`.

### Built-in public skills

DeerFlow ships skills including: `deep-research`, `github-deep-research`, `systematic-literature-review`, `academic-paper-review`, `consulting-analysis`, `data-analysis`, `chart-visualization`, `ppt-generation`, `newsletter-generation`, `code-documentation`, `web-design-guidelines`, `frontend-design`, `image-generation`, `video-generation`, `music-generation`, `podcast-generation`, `vercel-deploy-claimable`, `skill-creator`, `find-skills`, `bootstrap`, `surprise-me`, and `claude-to-deerflow`.

### How skills load

- `load_skills()` recursively scans `skills/{public,custom}` for `SKILL.md`, parses metadata, and reads enabled state from `extensions_config.json`.
- Enabled skills are listed in the agent's system prompt with their container paths — **progressively**, so only metadata sits in the base prompt until a skill is actually needed.

### Slash activation

Start a request with `/skill-name task` to load that skill's `SKILL.md` as hidden current-turn context for a single model call, e.g.:

```
/data-analysis analyze uploads/foo.csv
```

The resolver rejects leading whitespace, missing separators, reserved channel commands (`/new`, `/help`, `/bootstrap`, `/status`, `/models`, `/memory`), disabled skills, and skills outside a custom agent's whitelist. Activation is recorded as a `middleware:skill_activation` audit event.

### Installing skills

- **API**: `POST /api/skills/install` extracts a `.skill` ZIP archive into `custom/`. Standard optional frontmatter (`version`, `author`, `compatibility`) is accepted.
- **From Claude Code**: `npx skills add https://github.com/bytedance/deer-flow --skill <name>`.
- **Manage**: `GET /api/skills`, `GET /api/skills/{name}`, `PUT /api/skills/{name}` (enable/disable).

## Tools

`get_available_tools(groups, include_mcp, model_name, subagent_enabled)` assembles the full toolset from four sources.

### 1. Sandbox tools

| Tool | Description |
|------|-------------|
| `bash` | Execute commands (with path translation; disabled by default on `LocalSandboxProvider`) |
| `ls` | Directory listing (tree format, max 2 levels) |
| `read_file` | Read file contents (optional line range) |
| `write_file` | Write/append (overwrites by default; `append` for end-of-file writes) |
| `str_replace` | Substring replacement (single or all occurrences; per-`(sandbox.id, path)` serialized) |

### 2. Built-in tools

| Tool | Description |
|------|-------------|
| `present_files` | Make output files visible to the user (only `/mnt/user-data/outputs`) |
| `ask_clarification` | Request clarification (intercepted by ClarificationMiddleware → interrupt) |
| `view_image` | Read an image as base64 (added only if the model supports vision) |
| `task` | Delegate to a sub-agent (only if `subagent_enabled`) |
| `setup_agent` | Bootstrap-only: persist a new custom agent's `SOUL.md` + `config.yaml` |
| `update_agent` | Custom-agent-only: persist self-updates to the current agent |

### 3. Community tools

| Tool | Provider |
|------|----------|
| Web search | Tavily (5 results default) |
| Web fetch | Tavily (4KB limit) / Jina AI reader (readability extraction) |
| Web scraping | Firecrawl |
| Image search | DuckDuckGo |
| ACP agents | `invoke_acp_agent` — invoke external ACP-compatible agents |

### 4. MCP tools

Tools from any enabled Model Context Protocol server (see below).

## MCP servers

DeerFlow integrates MCP via `langchain-mcp-adapters`' `MultiServerMCPClient`.

- **Transports**: stdio (command-based), SSE, HTTP.
- **OAuth (HTTP/SSE)**: token endpoint flows (`client_credentials`, `refresh_token`) with automatic refresh + Authorization header injection.
- **Lazy + cached**: tools load on first use via `get_cached_mcp_tools()`; cache invalidates on config mtime change. `POST /api/mcp/cache/reset` forces a reload.
- **Deferred tools** (if `tool_search.enabled`): MCP tool schemas are hidden until promoted via the `tool_search` tool, keeping the context lean. Sub-agents withhold full schemas the same way.

Configure servers in `extensions_config.json` (see [Configuration](Configuration)) or at runtime via `PUT /api/mcp/config`. Full guide: [`backend/docs/MCP_SERVER.md`](../backend/docs/MCP_SERVER.md).

## Guardrails

Optional pre-tool-call authorization via the `GuardrailMiddleware` and a pluggable `GuardrailProvider` protocol (`guardrails.enabled` in config). Each tool call is evaluated; a deny returns an error `ToolMessage`. Three provider options:

- Built-in `AllowlistProvider` (zero dependencies)
- OAP policy providers (e.g. `aport-agent-guardrails`)
- Custom providers

See [`backend/docs/GUARDRAILS.md`](../backend/docs/GUARDRAILS.md).

## Claude Code integration

The `claude-to-deerflow` skill lets you drive a running DeerFlow instance from [Claude Code](https://docs.anthropic.com/en/docs/claude-code):

```bash
npx skills add https://github.com/bytedance/deer-flow --skill claude-to-deerflow
```

Then use `/claude-to-deerflow` in Claude Code to send messages, choose execution modes (flash/standard/pro/ultra), check health, list models/skills/agents, manage threads, and upload files. See [`skills/public/claude-to-deerflow/SKILL.md`](../skills/public/claude-to-deerflow/SKILL.md).
