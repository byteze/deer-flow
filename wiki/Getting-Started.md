# Getting Started

This page walks you from a fresh clone to a running DeerFlow instance.

## Prerequisites

| Tool | Version | Needed for |
|------|---------|-----------|
| Python | 3.12+ | Backend |
| Node.js | 22+ | Frontend |
| pnpm | 10.26.2+ | Frontend |
| [uv](https://docs.astral.sh/uv/) | latest | Backend dependency management |
| nginx | any recent | Unified reverse proxy (`make dev`) |
| Docker | latest | Docker deployment & isolated sandbox |
| LLM API key | — | At least one model provider |

Run `make check` to verify Node.js, pnpm, uv, and nginx are present.

## One-Line Agent Setup

If you use Claude Code, Codex, Cursor, Windsurf, or another coding agent, hand it this prompt:

```text
Help me clone DeerFlow if needed, then bootstrap it for local development by following https://raw.githubusercontent.com/bytedance/deer-flow/main/Install.md
```

The agent will clone the repo, prefer Docker when available, and stop with the exact next command plus any config you still need to provide.

## Manual Quick Start

### 1. Clone

```bash
git clone https://github.com/bytedance/deer-flow.git
cd deer-flow
```

### 2. Run the setup wizard

```bash
make setup
```

This interactive wizard (≈2 minutes) helps you choose an LLM provider, an optional web-search provider, and execution/safety preferences (sandbox mode, bash access, file-write tools). It generates a minimal `config.yaml` and writes your keys to `.env`.

- `make doctor` — verify your setup at any time and get actionable fix hints.
- `make config` — copy the full `config.example.yaml` template if you prefer to edit manually.
- `make config-upgrade` — auto-merge new fields when the config schema version changes.

See **[Configuration](Configuration)** for the full reference (CLI-backed providers, OpenRouter, Responses API, vLLM, and more).

### 3. Run

#### Option A — Docker (recommended)

Development (hot-reload, source mounts):

```bash
make docker-init    # Pull sandbox image (only once, or on image updates)
make docker-start   # Start services (auto-detects sandbox mode from config.yaml)
```

Production (builds images locally, mounts runtime config and data):

```bash
make up     # Build images and start all production services
make down   # Stop and remove containers
```

#### Option B — Local development

```bash
make install        # Backend + frontend deps + pre-commit hooks
make setup-sandbox  # (optional) pre-pull sandbox image
make dev            # Start Gateway + Frontend + Nginx
```

### 4. Access

Open <http://localhost:2026>.

## Startup Modes

| | Local Foreground | Local Daemon | Docker Dev | Docker Prod |
|---|---|---|---|---|
| **Dev** | `make dev` | `make dev-daemon` | `make docker-start` | — |
| **Prod** | `make start` | `make start-daemon` | — | `make up` |

| Action | Local | Docker Dev | Docker Prod |
|---|---|---|---|
| **Stop** | `make stop` | `make docker-stop` | `make down` |
| **Restart** | `./scripts/serve.sh --restart [flags]` | `./scripts/docker.sh restart` | — |

Development mode enables hot-reload; production mode uses a pre-built frontend. The agent runtime always runs inside the Gateway; nginx exposes it at `/api/langgraph/*`.

## Platform notes

- **Linux + Docker** is the recommended target for a persistent server. macOS and Windows are best treated as development/evaluation environments.
- On **Windows**, run the local flow from **Git Bash** (not `cmd.exe`/PowerShell; WSL is not guaranteed).
- On **Linux**, if Docker commands fail with `permission denied ... docker.sock`, add your user to the `docker` group and re-login. See [CONTRIBUTING.md](../CONTRIBUTING.md#linux-docker-daemon-permission-denied).
- In restricted networks, export `UV_INDEX_URL` and `NPM_REGISTRY` mirrors before building Docker images.

## Next steps

- Pick and configure your models → **[Configuration](Configuration)**
- Understand how it all fits together → **[Architecture](Architecture)**
- Connect a chat app → **[IM Channels](IM-Channels)**
