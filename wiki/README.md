# DeerFlow Project Wiki

This folder contains the DeerFlow project wiki — a structured set of documentation pages. Start at **[Home](Home.md)**.

These pages use GitHub-wiki-style links (e.g. `[Architecture](Architecture)`), so they render correctly both here in the repository and when published to the GitHub Wiki.

## Pages

| Page | Description |
|------|-------------|
| [Home](Home.md) | Overview and wiki map |
| [Getting Started](Getting-Started.md) | Install, setup wizard, first run |
| [Architecture](Architecture.md) | System layout, routing, harness/app split, middleware |
| [Core Concepts](Core-Concepts.md) | Skills, sub-agents, sandbox, context engineering, memory |
| [Configuration](Configuration.md) | `config.yaml`, `extensions_config.json`, models, env vars |
| [Skills & Tools](Skills-and-Tools.md) | Skills, built-in tools, MCP, guardrails |
| [Sub-Agents & Sandbox](Sub-Agents-and-Sandbox.md) | Task delegation, isolated execution, filesystem |
| [Memory System](Memory-System.md) | Long-term memory, per-user isolation, facts |
| [IM Channels](IM-Channels.md) | Telegram, Slack, Feishu, DingTalk, WeChat, WeCom, Discord |
| [Embedded Python Client](Embedded-Python-Client.md) | Using DeerFlow as a library |
| [Observability & Tracing](Observability-and-Tracing.md) | LangSmith and Langfuse |
| [Deployment](Deployment.md) | Sizing, Docker production, security |
| [Frontend](Frontend.md) | Next.js web UI architecture |
| [Development Guide](Development-Guide.md) | Dev setup, testing, contributing |
| [FAQ & Troubleshooting](FAQ-and-Troubleshooting.md) | Common issues and fixes |

## Publishing to the GitHub Wiki

To publish these pages to the repository's GitHub Wiki, copy them into the wiki's git repository (the page filenames already match the link slugs):

```bash
git clone https://github.com/<owner>/deer-flow.wiki.git
cp wiki/*.md deer-flow.wiki/
cd deer-flow.wiki && git add . && git commit -m "Sync project wiki" && git push
```

`_Sidebar.md` is rendered as the wiki sidebar; `Home.md` is the landing page.
