# FAQ & Troubleshooting

Common questions and fixes. If something here is out of date, the source of truth is the main [README](../README.md), [backend/CLAUDE.md](../backend/CLAUDE.md), and [backend/docs/](../backend/docs/).

## General

**Q: What is DeerFlow 2.0, and how does it relate to 1.0?**
2.0 is a ground-up rewrite — a **super agent harness** built on LangGraph/LangChain. It shares no code with v1. The original Deep Research framework lives on the [`1.x` branch](https://github.com/bytedance/deer-flow/tree/main-1.x).

**Q: Which models should I use?**
DeerFlow is model-agnostic (any OpenAI-compatible API). It performs best with long context (100k+), reasoning, multimodal input, and strong tool-use. See [Configuration → Models](Configuration#model-configuration).

**Q: How do I verify my setup?**
`make doctor` — it checks your config and gives actionable hints.

## Setup & startup

**Q: `make dev` fails complaining about config.**
`make dev` requires a valid `config.yaml` in the project root. Run `make setup` first. Override the location with `DEER_FLOW_CONFIG_PATH`, or the root with `DEER_FLOW_PROJECT_ROOT`.

**Q: Docker commands fail with `permission denied ... /var/run/docker.sock` (Linux).**
Add your user to the `docker` group and re-login. See [CONTRIBUTING.md](../CONTRIBUTING.md#linux-docker-daemon-permission-denied).

**Q: Slow dependency installs / Docker builds in a restricted network.**
Export mirrors before building: `UV_INDEX_URL=https://pypi.tuna.tsinghua.edu.cn/simple` and `NPM_REGISTRY=https://registry.npmmirror.com`.

**Q: Windows — the bash service scripts don't work.**
Run the local flow from **Git Bash**. `cmd.exe`/PowerShell aren't supported, and WSL isn't guaranteed (some scripts need Git-for-Windows utilities like `cygpath`).

**Q: Do I need to restart after editing `config.yaml`?**
Most per-run fields hot-reload on the next message. **Restart-required** fields: `database`, `checkpointer`, `run_events`, `stream_bridge`, `sandbox`, `log_level`, `channels`, `channel_connections`. See [Configuration](Configuration#config-versioning--hot-reload).

**Q: A provider module is missing (e.g. Gemini).**
DeerFlow surfaces an actionable install hint, e.g. `uv add langchain-google-genai`.

## Performance & scaling

**Q: Can I run multiple Gateway workers in production?**
No — keep `GATEWAY_WORKERS=1`. The Gateway holds run state in process; without a shared cross-worker stream bridge (not yet available), more workers break run cancellation, SSE reconnects, de-duplication, and IM channels. Scale a single worker up with more CPU/RAM. See [Deployment](Deployment#single-gateway-worker).

**Q: How much hardware do I need?**
See the [sizing table](Deployment#deployment-sizing). 2 vCPU / 4 GB is usually not enough. If CPU/memory stays pinned, reduce concurrent runs first.

## Memory

**Q: Memory updates / first message hang for a long time in a restricted network.**
`tiktoken` may download BPE data from a public endpoint on first use. Set `memory.token_counting: char` for a network-free CJK-aware estimate. Failed `tiktoken` loads are cached with a 600s cooldown so callers fall back automatically. See [Memory System → Token counting](Memory-System#token-counting) (issues #3402/#3429).

**Q: My memory has duplicate facts.**
Duplicate fact content is skipped at apply time (whitespace-normalized). To migrate legacy data into the per-user layout, run `PYTHONPATH=. python scripts/migrate_user_isolation.py`.

## Sandbox & tools

**Q: `bash` isn't available to the agent.**
With `LocalSandboxProvider`, host `bash` is disabled by default (it's not a secure isolation boundary). Use `AioSandboxProvider` for isolated shell access, or re-enable host bash only for fully trusted local workflows. See [Sub-Agents & Sandbox](Sub-Agents-and-Sandbox).

**Q: My MCP server config changes aren't picked up.**
Tools are cached and invalidated on config mtime. Force a reload with `POST /api/mcp/cache/reset`, or save via `PUT /api/mcp/config`.

**Q: ACP agent fails with `[Errno 2]` / not ACP-compatible.**
The standard `codex` CLI isn't an ACP adapter by itself. Configure a wrapper such as `npx -y @zed-industries/codex-acp`. Missing executables now return an actionable error instead of a raw errno.

## Browser / network

**Q: CORS errors from a split-origin or port-forwarded client.**
The nginx endpoint is same-origin by default. Set `GATEWAY_CORS_ORIGINS` to comma-separated exact origins (e.g. `http://localhost:3000`); both CORS and CSRF checks read it. See [Deployment](Deployment#cors--same-origin).

**Q: IM channel can't reach the Gateway in Docker.**
Channels run inside the `gateway` container, so `localhost` points back at it. Use `http://gateway:8001/api` and `http://gateway:8001`, or set `DEER_FLOW_CHANNELS_LANGGRAPH_URL` / `DEER_FLOW_CHANNELS_GATEWAY_URL`. See [IM Channels](IM-Channels#docker-note).

## Security

**Q: Is it safe to expose DeerFlow on a network?**
By default DeerFlow is meant for a **local trusted environment (loopback only)**. It has high-privilege capabilities (command execution, file IO). For cross-network deployment, add an IP allowlist, an authentication gateway, and network isolation. See [Deployment → Security Notice](Deployment#-security-notice).

## Still stuck?

- Search existing [issues](https://github.com/bytedance/deer-flow/issues).
- Check the detailed backend docs in [`backend/docs/`](../backend/docs/).
- Report security issues per [SECURITY.md](../SECURITY.md).
