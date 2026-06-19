# 🦌 DeerFlow Wiki

Welcome to the **DeerFlow 2.0** project wiki — a comprehensive guide to understanding, deploying, extending, and contributing to DeerFlow.

> **DeerFlow** (**D**eep **E**xploration and **E**fficient **R**esearch **Flow**) is an open-source **super agent harness** that orchestrates **sub-agents**, **memory**, and **sandboxes** to do almost anything — powered by **extensible skills**.

DeerFlow is built on **LangGraph** and **LangChain** and ships batteries-included: a filesystem, persistent memory, skills, sandbox-aware execution, and the ability to plan and spawn sub-agents for complex, multi-step tasks.

- 🌐 Official website: <https://deerflow.tech>
- 📦 Repository: <https://github.com/bytedance/deer-flow>
- 📄 License: [MIT](../LICENSE)

> **DeerFlow 2.0 is a ground-up rewrite.** It shares no code with v1. The original Deep Research framework lives on the [`1.x` branch](https://github.com/bytedance/deer-flow/tree/main-1.x).

---

## What can DeerFlow do?

DeerFlow started as a Deep Research framework, then grew into a general-purpose **harness** — a runtime that gives agents the infrastructure to actually get work done:

- **Deep research** with multi-source synthesis and citations
- **Report, slide, and web-page generation** with generated visuals
- **Data analysis, charts, and dashboards**
- **Podcast / music / image / video generation**
- **Code documentation and software automation**
- …and almost anything else you build a skill for.

---

## Wiki Map

| Page | What you'll find |
|------|------------------|
| **[Getting Started](Getting-Started)** | Install, the setup wizard, first run, Docker vs. local |
| **[Architecture](Architecture)** | System layout, request routing, harness/app split, runtime |
| **[Core Concepts](Core-Concepts)** | Skills, sub-agents, sandbox, context engineering, memory |
| **[Configuration](Configuration)** | `config.yaml`, `extensions_config.json`, models, env vars |
| **[Skills & Tools](Skills-and-Tools)** | Skill system, built-in tools, MCP servers |
| **[Sub-Agents & Sandbox](Sub-Agents-and-Sandbox)** | Task delegation, isolated execution, the filesystem |
| **[Memory System](Memory-System)** | Long-term memory, per-user isolation, fact extraction |
| **[IM Channels](IM-Channels)** | Telegram, Slack, Feishu, DingTalk, WeChat, WeCom, Discord |
| **[Embedded Python Client](Embedded-Python-Client)** | Using DeerFlow as a library |
| **[Observability & Tracing](Observability-and-Tracing)** | LangSmith and Langfuse integration |
| **[Deployment](Deployment)** | Sizing, Docker production, security hardening |
| **[Frontend](Frontend)** | Next.js web UI architecture |
| **[Development Guide](Development-Guide)** | Dev setup, testing, contributing, code style |
| **[FAQ & Troubleshooting](FAQ-and-Troubleshooting)** | Common issues and fixes |

---

## Quick links

- **One-line agent setup**: hand a coding agent the prompt in [Getting Started](Getting-Started#one-line-agent-setup).
- **Try it in 2 minutes**: `make setup` then `make dev`, open <http://localhost:2026>.
- **Verify your setup**: `make doctor`.

---

## Acknowledgments

DeerFlow stands on the shoulders of giants — especially [LangChain](https://github.com/langchain-ai/langchain) and [LangGraph](https://github.com/langchain-ai/langgraph). See the main [README](../README.md) for the full list of contributors and credits.
