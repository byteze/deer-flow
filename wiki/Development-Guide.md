# Development Guide

How to set up a dev environment, run the test suites, and contribute to DeerFlow. For the full contributor policy, see [CONTRIBUTING.md](../CONTRIBUTING.md).

## Repository layout

```
deer-flow/
├── Makefile                 # Root commands (setup, check, install, dev, stop, up/down)
├── config.example.yaml      # Full config reference (config_version)
├── extensions_config.example.json
├── backend/                 # Python backend (harness + app)
│   ├── packages/harness/    # deerflow-harness package (import: deerflow.*)
│   ├── app/                 # FastAPI Gateway + IM channels (import: app.*)
│   ├── tests/               # Backend test suite
│   ├── docs/                # Backend documentation
│   └── langgraph.json       # LangGraph Studio graph registry
├── frontend/                # Next.js web UI
├── skills/                  # Agent skills (public committed, custom gitignored)
├── docker/                  # Docker assets
├── scripts/                 # Helper scripts
└── docs/                    # Project-level design docs, plans, specs
```

See [Architecture → Harness/App split](Architecture#the-harness--app-split) for the import firewall (`deerflow.*` never imports `app.*`, enforced by CI).

## Common commands

### Root (full application)

```bash
make check      # verify Node.js 22+, pnpm, uv, nginx
make install    # install backend + frontend deps + pre-commit hooks
make setup      # interactive config wizard
make doctor     # verify setup, get fix hints
make dev        # start Gateway + Frontend + Nginx (http://localhost:2026)
make stop       # stop all services
make up / down  # Docker production
```

### Backend (`cd backend`)

```bash
make install            # backend deps
make dev                # Gateway API with reload (port 8001)
make gateway            # Gateway API without reload
make test               # run all backend tests
make test-blocking-io   # strict Blockbuster runtime gate on tests/blocking_io/
make lint               # ruff lint
make format             # ruff format
make detect-blocking-io # inventory blocking IO that may block the event loop
```

### Frontend (`cd frontend`)

```bash
pnpm dev / build / start
pnpm check          # lint + typecheck (run before committing)
pnpm test / test:e2e
```

## Testing

### Backend — TDD is mandatory

> **Every new feature or bug fix MUST be accompanied by unit tests. No exceptions.**

- Write tests in `backend/tests/` as `test_<feature>.py`.
- Run the full suite before and after a change: `make test`.
- For lightweight modules, prefer pure unit tests with no external deps.
- For circular-import issues, add a `sys.modules` mock in `tests/conftest.py`.

```bash
make test
PYTHONPATH=. uv run pytest tests/test_<feature>.py -v
```

### Notable regression suites

- **Harness boundary**: `tests/test_harness_boundary.py` — `deerflow.*` must never import `app.*`.
- **Blocking-IO runtime gate** (`tests/blocking_io/`): wraps items in a strict Blockbuster context scoped to `app.*`/`deerflow.*`; any sync blocking IO on the event loop through DeerFlow code raises `BlockingError`. Runs on every PR (`.github/workflows/backend-blocking-io-tests.yml`, hard-fail).
- **Reload boundary**: `tests/test_reload_boundary.py` pins the startup-only field registry.
- **Gateway conformance**: `TestGatewayConformance` in `tests/test_client.py` validates the embedded client against Gateway Pydantic models.
- **Docker/provisioner**: `tests/test_docker_sandbox_mode_detection.py`, `tests/test_provisioner_kubeconfig.py`.

CI runs these for every PR via `.github/workflows/backend-unit-tests.yml`.

### Blocking-IO tooling

`make detect-blocking-io` statically scans `app/`, `packages/harness/deerflow/`, and `scripts/` with AST, reporting blocking IO reachable from async code. It prints a summary and writes full JSON to `.deer-flow/blocking-io-findings.json` (fields: `priority`, `location`, `blocking_call`, `event_loop_exposure`, `reason`, `code`). `priority` is a deterministic review ordering, **not** proof of a bug. It's informational and not run from CI in this round. For diff-scoped findings, `scripts/scan_changed_blocking_io.py` reports on added lines of `git diff <base>...HEAD`.

## Code style

### Python (backend)

- Linter/formatter: **`ruff`**
- Line length: **240**
- Python 3.12+ with type hints
- Double quotes, 4-space indentation

### TypeScript (frontend)

- ESLint + Prettier, enforced import ordering, `@/*` path alias
- Run `pnpm check` before committing

## Documentation policy

> **Always update `README.md` and `CLAUDE.md` after every code change.**

- `README.md` — user-facing changes (features, setup, usage)
- `CLAUDE.md` — development changes (architecture, commands, internal systems)
- Keep docs synchronized with the codebase.

## Configuration changes

When changing the config schema, bump `config_version` in `config.example.yaml` and, for restart-required fields, update `config/reload_boundary.py::STARTUP_ONLY_FIELDS` (drift is pinned by `tests/test_reload_boundary.py`).

## Where to learn more

- Backend internals: [`backend/CLAUDE.md`](../backend/CLAUDE.md), [`backend/docs/`](../backend/docs/)
- Frontend internals: [`frontend/CLAUDE.md`](../frontend/CLAUDE.md)
- Design docs, plans, specs: [`docs/`](../docs/)
- Contribution workflow: [CONTRIBUTING.md](../CONTRIBUTING.md), [CODE_OF_CONDUCT.md](../CODE_OF_CONDUCT.md)
