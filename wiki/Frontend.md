# Frontend

A minimalistic, modern web interface for DeerFlow — a stateful chat application that streams agent responses, renders artifacts, and manages skills/tools/memory/channels.

Source: `frontend/`.

## Tech stack

- **Framework**: [Next.js 16](https://nextjs.org/) (App Router)
- **UI**: [React 19](https://react.dev/), [Tailwind CSS 4](https://tailwindcss.com/), [Shadcn UI](https://ui.shadcn.com/), [MagicUI](https://magicui.design/), [React Bits](https://reactbits.dev/)
- **AI integration**: [LangGraph SDK](https://www.npmjs.com/package/@langchain/langgraph-sdk), [Vercel AI Elements](https://vercel.com/ai-sdk/ai-elements)
- **Language/tooling**: TypeScript 5.8, pnpm 10.26.2

## Prerequisites

- Node.js 22+
- pnpm 10.26.2+

## Quick start

```bash
cd frontend
pnpm install
cp .env.example .env     # edit as needed
pnpm dev                 # http://localhost:3000 (Turbopack)
```

For the standard full-stack flow, use `make dev` from the project root — nginx proxies the frontend and backend together at <http://localhost:2026>.

## Data flow

```
Frontend (Next.js) ──▶ LangGraph SDK ──▶ Gateway (lead_agent)
                                            ├── Sub-Agents
                                            └── Tools & Skills
```

1. User input → thread hooks (`core/threads/hooks.ts`) → LangGraph SDK streaming
2. Stream events update thread state (messages, artifacts, todos)
3. TanStack Query manages server state; localStorage stores user settings
4. Components subscribe to thread state and render updates

## Source layout (`src/`)

| Path | Contents |
|------|----------|
| `app/` | Next.js App Router routes — `/` (landing), `/workspace/chats/[thread_id]` (chat) |
| `components/ui/` | Shadcn UI primitives (generated — don't hand-edit) |
| `components/ai-elements/` | Vercel AI SDK elements (generated — don't hand-edit) |
| `components/workspace/` | Chat page components (messages, artifacts, settings) |
| `components/landing/` | Landing page sections |
| `core/threads/` | Thread creation, streaming, state (hooks + types) |
| `core/api/` | LangGraph client singleton (`getAPIClient()`) |
| `core/artifacts/` | Artifact loading and caching |
| `core/channels/` | IM channel connections (catalog, connect/runtime-config API + hooks) |
| `core/skills/` · `core/mcp/` · `core/memory/` | Skills, MCP, memory features |
| `core/settings/` | User preferences in localStorage |
| `core/i18n/` | Internationalization (en-US, zh-CN) |
| `hooks/` · `lib/` · `styles/` | Shared hooks, utilities (`cn()`), global CSS |
| `server/` | Server-side code (better-auth — not yet active) |

## Key patterns

- **Server Components by default**; `"use client"` only for interactive components.
- **Thread hooks** (`useThreadStream`, `useSubmitThread`, `useThreads`) are the primary API interface.
- **LangGraph client** is a singleton via `getAPIClient()`.
- **Environment validation** uses `@t3-oss/env-nextjs` + Zod (`src/env.js`); skip with `SKIP_ENV_VALIDATION=1`.
- **Path alias** `@/*` → `src/*`.

## Environment variables

Backend URLs are optional — nginx proxy is the default:

```bash
NEXT_PUBLIC_BACKEND_BASE_URL=http://localhost:8001
NEXT_PUBLIC_LANGGRAPH_BASE_URL=http://localhost:8001/api
```

Leave unset for the standard `make dev` / Docker flow, where nginx serves `/api/langgraph/*` and rewrites it to Gateway's native `/api/*`.

## Scripts

| Command | Purpose |
|---------|---------|
| `pnpm dev` | Dev server (Turbopack) |
| `pnpm build` / `pnpm start` | Production build / serve |
| `pnpm check` | Lint + type check (run before committing) |
| `pnpm lint` / `pnpm lint:fix` | ESLint |
| `pnpm typecheck` | `tsc --noEmit` |
| `pnpm test` | Unit tests (Vitest, under `tests/unit/`) |
| `pnpm test:e2e` | E2E tests (Playwright/Chromium, mocked backend, under `tests/e2e/`) |

One-time E2E setup: `pnpm exec playwright install chromium`.

## Code style

- Enforced import ordering (builtin → external → internal → parent → sibling), alphabetized, grouped. Inline type imports: `import { type Foo }`.
- Prefix unused vars with `_`.
- Use `cn()` from `@/lib/utils` for conditional Tailwind classes.
- `ui/` and `ai-elements/` are registry-generated — don't manually edit.
