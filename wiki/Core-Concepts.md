# Core Concepts

DeerFlow 2.0 is a **super agent harness**: a runtime that gives an agent the infrastructure to get real work done. Five concepts make that possible.

## 1. Skills & Tools

**Skills** are what let DeerFlow do *almost anything*. A skill is a structured capability module — a `SKILL.md` Markdown file that defines a workflow, best practices, and references to supporting resources.

- DeerFlow ships built-in skills for research, report generation, slides, web pages, charts, image/video/music/podcast generation, and more.
- Skills are **loaded progressively** — only when the task needs them — keeping the context window lean even for token-sensitive models.
- Activate a skill for a single turn with `/skill-name`, e.g. `/data-analysis analyze uploads/foo.csv`.
- Add your own, replace built-ins, or combine them into compound workflows.

**Tools** follow the same philosophy: a core toolset (web search, web fetch, file operations, bash) plus custom tools via MCP servers and Python functions.

→ Details: **[Skills & Tools](Skills-and-Tools)**

## 2. Sub-Agents

Complex tasks rarely fit in a single pass, so DeerFlow decomposes them. The lead agent can spawn **sub-agents** on the fly — each with its own scoped context, tools, and termination conditions.

- Sub-agents run in parallel when possible, report structured results, and the lead agent synthesizes everything.
- A research task might fan out into many sub-agents, each exploring a different angle, then converge into one report — or a website, or a slide deck.

→ Details: **[Sub-Agents & Sandbox](Sub-Agents-and-Sandbox)**

## 3. Sandbox & File System

DeerFlow doesn't just *talk* about doing things — it has its own computer. Each task gets an execution environment with a full filesystem view.

```
# Paths inside the sandbox container
/mnt/user-data/
├── uploads/      ← your files
├── workspace/    ← the agent's working directory
└── outputs/      ← final deliverables

/mnt/skills/      ← skills (public + custom)
```

- `AioSandboxProvider` runs shell execution inside **isolated Docker containers**.
- `LocalSandboxProvider` maps file tools to per-thread host directories; host `bash` is **disabled by default** (it is not a secure isolation boundary).

→ Details: **[Sub-Agents & Sandbox](Sub-Agents-and-Sandbox)**

## 4. Context Engineering

DeerFlow stays sharp across long, multi-step tasks by managing context aggressively:

- **Isolated sub-agent context** — each sub-agent runs in its own context and can't see the lead agent's or siblings' context, keeping it focused.
- **Summarization** — completed sub-tasks are summarized, intermediate results are offloaded to the filesystem, and stale context is compressed.
- **Strict tool-call recovery** — when a provider interrupts a tool-call loop, DeerFlow strips raw tool-call metadata on forced-stop messages and injects placeholder tool results for dangling calls, so strict OpenAI-compatible reasoning models don't fail on malformed history.

## 5. Long-Term Memory

Most agents forget everything when a conversation ends. DeerFlow remembers.

Across sessions, DeerFlow builds a persistent memory of your profile, preferences, and accumulated knowledge — stored locally, under your control. Duplicate facts are skipped at apply time so memory doesn't grow unbounded.

→ Details: **[Memory System](Memory-System)**

---

## Putting it together

A typical complex run:

1. The lead agent reads your request, injects relevant **memory** and **skills**.
2. It plans, optionally entering **plan mode** with a todo list.
3. It spawns **sub-agents** to work angles in parallel, each in an isolated **sandbox**.
4. Sub-agents write intermediate files to the **filesystem**; the lead agent **summarizes** and synthesizes.
5. Final deliverables land in `/mnt/user-data/outputs/` and are surfaced via `present_files`.
6. The conversation is queued for **memory** extraction for next time.
