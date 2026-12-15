# Control Tower Deployment — all-dev-hermesagent

**There is no CT engine in this snap.** The plugin is deprecated and was removed
in 0.16.0 — no `ct-engine` daemon, no content plugs, no `ct-client` hooks, and
the `ct-callback-url` / `ct-node-id` / `ct-deployment-id` / `ct-snap-name` keys
**do nothing**. Do not send them; they are silently ignored.

Control Tower still deploys and configures this snap normally — install/refresh,
`snap set`, interface connections, service actions. What it no longer gets is
callbacks (`message_initial`, `app_started`, `update_complete`, …). Deployment
success is observed from snapd state, not from an agent callback.

Verify any deployment with `sudo all-dev-hermesagent.sim-doctor` — it exits
non-zero if the environment is broken.

## Deployment payload

```json
{
  "snaps": [
    {
      "name": "all-dev-hermesagent",
      "channel": "latest/beta",
      "refresh": true
    }
  ],
  "snap_config": [
    {
      "snap": "all-dev-hermesagent",
      "settings": {
        "openrouter-api-key": "<OPENROUTER_API_KEY>",
        "model": "openrouter/deepseek/deepseek-r1",

        "dashboard-username": "admin",
        "dashboard-password": "<STRONG_PASSWORD>",
        "webapp": "enabled",
        "webapp-port": "9120",
        "dashboard-service": "disabled",

        "config-watcher-service": "enabled",
        "gateway-service": "auto",
        "agent-service": "disabled",
        "acp-service": "disabled",

        "log-level": "info",
        "git-user-name": "Hermes Agent",
        "git-user-email": "hermes@<node>.local"
      }
    }
  ],
  "interface_connections": [
    { "plug": "all-dev-hermesagent:browser-support",  "slot": ":browser-support",  "action": "connect" },
    { "plug": "all-dev-hermesagent:opengl",           "slot": ":opengl",           "action": "connect" },
    { "plug": "all-dev-hermesagent:removable-media",  "slot": ":removable-media",  "action": "connect" },
    { "plug": "all-dev-hermesagent:ssh-keys",         "slot": ":ssh-keys",         "action": "connect" }
  ],
  "post_service_actions": []
}
```

The web UI is the **Webapp** on port 9120 (`http://<node>:9120`), served by
the gateway; the deprecated Web Dashboard (9119) is switched off with
`dashboard-service=disabled`. Both sign in with `dashboard-username` /
`dashboard-password`, which must be set for the Webapp to listen beyond
loopback. The Webapp needs snap **0.21.0** or later, hence `latest/beta` until
it reaches stable.

`network` and `network-bind` auto-connect; the four above are manual-connect
interfaces. On a store install they were observed to auto-connect too, but
declaring them is harmless and makes the deployment explicit.

## Every key that actually exists

Anything not in this list is ignored. Verified against the shipped 0.21.0
`configure` hook, not from documentation.

### LLM providers → `.env`
`openai-api-key` · `openai-base-url` · `openrouter-api-key` ·
`anthropic-api-key` · `gemini-api-key` · `deepseek-api-key` · `xai-api-key`

### Tool providers → `.env`
`exa-api-key` · `tavily-api-key` · `firecrawl-api-key`

### Messaging → `.env`
`telegram-bot-token` · `telegram-allowed-users` · `discord-bot-token` ·
`discord-allowed-users` · `slack-bot-token` · `slack-app-token`

Setting any messaging token brings the gateway up automatically when
`gateway-service=auto`; removing all of them takes it down.

### Webapp (port 9120) — the web UI
`webapp` (`enabled` default | `disabled`) · `webapp-host` · `webapp-port`
(default `9120`)

Upstream's replacement for the Web Dashboard: the browser-hosted Hermes
Desktop, served by the gateway process. It signs in with the dashboard
credentials below and binds `0.0.0.0` when they exist, `127.0.0.1` otherwise
(override with `webapp-host`). Changing these keys restarts the gateway.

### Sign-in, and the deprecated Web Dashboard (port 9119)
`dashboard-username` · `dashboard-password` · `dashboard-password-hash` ·
`dashboard-session-secret` · `dashboard-host`

The dashboard binds **loopback only** until a username+password exists — a
non-loopback bind always requires an auth provider. The plaintext password is
scrypt-hashed by the configure hook and dropped from snap config immediately;
only the hash persists.

### OpenAI-compatible API server (port 8642)
`api-server-enabled` · `api-server-key` · `api-server-host` ·
`api-server-port` · `api-server-model-name` · `api-server-cors-origins`

Hosted **inside the gateway process**, so enabling it also starts the gateway
even with no messaging platform configured.

⚠️ **The key must be ≥16 chars and not a placeholder.** A weak key makes the
gateway refuse to start *entirely* — taking the messaging platforms down with
it — because the endpoint dispatches terminal-capable agent work. The configure
hook generates a strong 64-char key if you enable the API server without one.
`api-server-host` defaults to **0.0.0.0**; set `127.0.0.1` to keep it local.

### Model & settings → `config.yaml`
`model` · `model-provider` · `model-name` · `log-level`

### Simulated system
`workspace-dir` — where the agent works (default
`/var/snap/all-dev-hermesagent/common/home/workspace`)
`git-user-name` · `git-user-email` — identity on commits the agent makes

### Service control
`dashboard-service` · `gateway-service` · `agent-service` · `acp-service` ·
`config-watcher-service` — each `enabled` | `disabled`.
`gateway-service` also accepts **`auto`** (the default): the gateway always
runs, because it hosts the cron scheduler and the Webapp as well as messaging
and the API server.

## Keys that do NOT exist

Sending these has no effect. `ct-callback-url`, `ct-node-id`,
`ct-deployment-id`, `ct-snap-name` (CT engine removed in 0.16.0);
`ollama-base-url`, `browserbase-api-key`, `browserbase-project-id`,
`personality` (documented historically, never implemented in the configure
hook).
