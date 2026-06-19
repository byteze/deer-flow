# IM Channels

DeerFlow can receive tasks from messaging apps. Channels **auto-start when configured** — no public IP, OAuth callback URL, or provider webhook route is required for any of them.

## Supported channels

| Channel | Transport | Difficulty |
|---------|-----------|-----------|
| Telegram | Bot API (long-polling) | Easy |
| Slack | Socket Mode | Moderate |
| Feishu / Lark | WebSocket | Moderate |
| WeChat | Tencent iLink (long-polling) | Moderate |
| WeCom | WebSocket | Moderate |
| DingTalk | Stream Push (WebSocket) | Moderate |
| Discord | — | Moderate |

## How it works

Channels talk to the Gateway through the `langgraph-sdk` HTTP client — the same path the frontend uses — so threads are created and managed server-side. The internal SDK client injects process-local internal auth plus a matching CSRF cookie/header pair, so the Gateway accepts state-changing requests from channel workers without browser session cookies.

Source: `backend/app/channels/`.

- `message_bus.py` — async pub/sub hub (inbound queue → dispatcher; outbound → callbacks)
- `store.py` — JSON persistence mapping `channel:chat[:topic]` → `thread_id`
- `manager.py` — dispatcher: creates threads, routes commands, streams or waits per channel
- `service.py` — manages the lifecycle of all configured channels
- per-platform: `slack.py`, `feishu.py`, `telegram.py`, `discord.py`, `dingtalk.py`

**Streaming vs. wait:** Feishu, Telegram, and (optionally) DingTalk stream incremental updates via `runs.stream(["messages-tuple", "values"])` and edit a single message/card in place. Slack and Discord use the final `runs.wait()` response.

## Configuration

In `config.yaml` under `channels`:

```yaml
channels:
  langgraph_url: http://localhost:8001/api   # Gateway LangGraph API base
  gateway_url: http://localhost:8001         # Gateway API URL

  # Optional global session defaults for all channels
  session:
    assistant_id: lead_agent
    config:
      recursion_limit: 100
    context:
      thinking_enabled: true
      is_plan_mode: false
      subagent_enabled: false

  telegram:
    enabled: true
    bot_token: $TELEGRAM_BOT_TOKEN
    allowed_users: []        # empty = allow all

  slack:
    enabled: true
    bot_token: $SLACK_BOT_TOKEN   # xoxb-...
    app_token: $SLACK_APP_TOKEN   # xapp-... (Socket Mode)
    allowed_users: []

  feishu:
    enabled: true
    app_id: $FEISHU_APP_ID
    app_secret: $FEISHU_APP_SECRET
    # domain: https://open.larksuite.com   # International

  dingtalk:
    enabled: true
    client_id: $DINGTALK_CLIENT_ID
    client_secret: $DINGTALK_CLIENT_SECRET
    card_template_id: ""     # optional: AI Card streaming (typewriter effect)

  wecom:
    enabled: true
    bot_id: $WECOM_BOT_ID
    bot_secret: $WECOM_BOT_SECRET

  wechat:
    enabled: false
    bot_token: $WECHAT_BOT_TOKEN
    ilink_bot_id: $WECHAT_ILINK_BOT_ID
    qrcode_login_enabled: true   # first-time QR bootstrap when bot_token absent
    state_dir: ./.deer-flow/wechat/state
```

Set the matching secrets in `.env` (`TELEGRAM_BOT_TOKEN`, `SLACK_BOT_TOKEN`/`SLACK_APP_TOKEN`, `FEISHU_APP_ID`/`FEISHU_APP_SECRET`, `WECHAT_*`, `WECOM_*`, `DINGTALK_*`).

### Session routing

- `assistant_id: lead_agent` calls the default LangGraph assistant directly.
- A custom agent name still routes through `lead_agent` with that value injected as `agent_name`, so the custom agent's SOUL/config takes effect.
- Per-channel and per-user `session` overrides are supported (see `wechat.session.users` example in the README).

### Docker note

In Docker Compose, channels run inside the `gateway` container, so `localhost` points back at that container. Use `http://gateway:8001/api` and `http://gateway:8001`, or set `DEER_FLOW_CHANNELS_LANGGRAPH_URL` / `DEER_FLOW_CHANNELS_GATEWAY_URL`.

## Chat commands

| Command | Description |
|---------|-------------|
| `/new` | Start a new conversation |
| `/status` | Show current thread info |
| `/models` | List available models |
| `/memory` | View memory |
| `/help` | Show help |

Messages without a command prefix are treated as regular chat.

## Per-platform setup

Condensed; see the main [README](../README.md#im-channels) for full steps.

- **Telegram** — `/newbot` via [@BotFather](https://t.me/BotFather), copy the token.
- **Slack** — create an app, add bot scopes (`app_mentions:read`, `chat:write`, `im:*`, `files:write`), enable Socket Mode (App-Level Token with `connections:write`), subscribe to `app_mention` + `message.im`.
- **Feishu/Lark** — enable Bot, add `im:message*` permissions, subscribe to `im.message.receive_v1` in **Long Connection** mode.
- **WeChat** — enable channel, set `WECHAT_BOT_TOKEN` or use QR bootstrap; token persists under `state_dir`.
- **WeCom** — create a bot, set `bot_id`/`bot_secret`, ensure `wecom-aibot-python-sdk` is installed.
- **DingTalk** — enable Robot in **Stream Mode**, set `client_id`/`client_secret`; optional AI Card template for streaming.

## User-owned channel connections

When `channel_connections` is enabled, logged-in users can bind Telegram, Slack, Discord, Feishu/Lark, DingTalk, WeChat, or WeCom from the sidebar / **Settings → Channels**. It's a user-binding layer on top of the existing `channels.*` transports — no public IP or callback URL needed.

- Telegram uses a deep-link `/start <code>` flow; others use `/connect <code>`.
- Incoming messages run under the connected DeerFlow user account (`owner_user_id` becomes the run `user_id`).
- Frontend APIs: `GET /api/channels/providers`, `GET /api/channels/connections`, `POST /api/channels/{provider}/connect`, `DELETE /api/channels/connections/{connection_id}`.

Note: `channels` and `channel_connections` are **startup-only** config (restart required). See [`backend/docs/IM_CHANNEL_CONNECTIONS.md`](../backend/docs/IM_CHANNEL_CONNECTIONS.md) for setup and security notes.
