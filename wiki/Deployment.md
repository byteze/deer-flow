# Deployment

This page covers sizing, Docker production deployment, and — critically — security hardening.

## Deployment sizing

| Target | Starting point | Recommended | Notes |
|--------|----------------|-------------|-------|
| Local eval / `make dev` | 4 vCPU, 8 GB RAM, 20 GB SSD | 8 vCPU, 16 GB RAM | One developer / one light session with hosted APIs. 2 vCPU / 4 GB is usually not enough. |
| Docker dev / `make docker-start` | 4 vCPU, 8 GB RAM, 25 GB SSD | 8 vCPU, 16 GB RAM | Image builds, bind mounts, sandbox containers need headroom. |
| Long-running server / `make up` | 8 vCPU, 16 GB RAM, 40 GB SSD | 16 vCPU, 32 GB RAM | Shared use, multi-agent runs, report generation, heavier sandboxes. |

- Numbers cover DeerFlow itself — size any local LLM separately.
- **Linux + Docker** is the recommended persistent-server target; macOS/Windows are dev/eval.
- If CPU or memory stays pinned, reduce concurrent runs first, then move up a tier.

## Docker production

`deploy.sh` (via `make up`/`make down`) builds images locally and mounts runtime config and data:

```bash
make up     # build images + start all production services
make down   # stop and remove containers

# Or split build/start:
./scripts/deploy.sh build      # build all images
./scripts/deploy.sh start      # start pre-built images
./scripts/deploy.sh down       # stop
```

Access: <http://localhost:2026>.

### Single Gateway worker

> The Gateway holds run state (RunManager + stream bridge) in process, so production defaults to **`GATEWAY_WORKERS=1`**. Without a shared cross-worker stream bridge (not yet available), raising the worker count breaks run cancellation, SSE reconnects, request de-duplication, and IM channels — nginx uses no sticky sessions and each worker keeps its own state. **Scale a single worker up** with more CPU/RAM (or move the database and sandbox onto dedicated tiers) instead of raising `GATEWAY_WORKERS`.

### CORS / same-origin

The unified nginx endpoint is same-origin by default and emits no browser CORS headers. For split-origin or port-forwarded clients, set `GATEWAY_CORS_ORIGINS` to comma-separated exact origins (e.g. `http://localhost:3000`); the Gateway then applies the CORS allowlist and matching CSRF origin checks.

### Production tips

- Disable API docs: `GATEWAY_ENABLE_DOCS=false` (hides `/docs`, `/redoc`, `/openapi.json`).
- Keep `state_dir` volumes persistent (e.g. WeChat auth state, run history).
- Generated artifacts with active content types (`text/html`, `application/xhtml+xml`, `image/svg+xml`) are forced to download as attachments to reduce XSS risk.

## ⚠️ Security Notice

DeerFlow has high-privilege capabilities — **system command execution, resource operations, and business logic invocation** — and is designed by default to be **deployed in a local trusted environment, accessible only via the `127.0.0.1` loopback interface**.

Deploying on untrusted networks (LAN, public cloud, multi-endpoint environments) without strict controls can lead to:

- **Unauthorized invocation** — third parties or scanners triggering high-risk operations (system commands, file read/write).
- **Compliance & legal risk** — if the agent is abused for attacks or data theft.

### Recommendations

If you must deploy cross-device/cross-network, implement strict measures:

- **IP allowlist** — `iptables` or firewall/switch ACLs denying all other IPs.
- **Authentication gateway** — a reverse proxy (e.g. nginx) with strong pre-authentication, blocking unauthenticated access.
- **Network isolation** — place the agent and trusted devices in the same dedicated VLAN.
- **Stay updated** — follow DeerFlow's security feature updates.

### Sandbox safety

- Prefer `AioSandboxProvider` (Docker isolation) for shell execution.
- With `LocalSandboxProvider`, host `bash` is disabled by default — re-enable only for fully trusted local workflows. See [Sub-Agents & Sandbox](Sub-Agents-and-Sandbox).

## More

- [Apple Container guide](../backend/docs/APPLE_CONTAINER.md)
- [Auth design](../backend/docs/AUTH_DESIGN.md) / [Auth upgrade](../backend/docs/AUTH_UPGRADE.md)
- [Guardrails](../backend/docs/GUARDRAILS.md)
- Project [SECURITY.md](../SECURITY.md)
