# Hermes (ALL Edition) — Setup Guide

This guide walks you through installing and configuring **all-dev-hermesagent**
(0.19.0) on a device. End users configure everything from the web dashboard or
Control Tower; the commands below are for operators with a shell on the device.
The full key reference is in `SNAP-CONFIG.md`.

## 🚀 Quick Setup

```bash
# 1. Install the local build
sudo snap install --dangerous all-dev-hermesagent_0.19.0_amd64.snap

# 2. Connect interfaces (network / network-bind are automatic)
sudo snap connect all-dev-hermesagent:browser-support
sudo snap connect all-dev-hermesagent:opengl
sudo snap connect all-dev-hermesagent:removable-media   # optional
sudo snap connect all-dev-hermesagent:ssh-keys          # optional — host SSH keys

# 3. Dashboard login — the dashboard binds 0.0.0.0 only once this is set
sudo snap set all-dev-hermesagent dashboard-username=admin dashboard-password='<password>'

# 4. Model provider + key (pick one provider)
sudo snap set all-dev-hermesagent model-provider=openrouter model-name=<model-id>
sudo snap set all-dev-hermesagent openrouter-api-key=sk-or-v1-...

# 5. Telegram (optional)
sudo snap set all-dev-hermesagent telegram-bot-token=<token-from-BotFather>
sudo snap set all-dev-hermesagent telegram-allowed-users=<your-telegram-user-id>
```

Then open `http://<device-ip>:9119` and sign in.

## 1. Interfaces

| Interface | Needed for |
|-----------|-----------|
| `network`, `network-bind` | Auto-connected |
| `browser-support` | Browser tools — CLI (`sudo all-dev-hermesagent.hermes`) only, never the daemons |
| `opengl` | Bundled Chrome / rendering |
| `removable-media` | Optional — workspace on external storage |
| `ssh-keys` | Optional — host SSH keys |

```bash
snap connections all-dev-hermesagent
```

## 2. Dashboard

* **URL**: `http://<device-ip>:9119`
* **Bind**: `0.0.0.0` once `dashboard-username` + `dashboard-password` are set;
  until then it stays on `127.0.0.1` (upstream refuses an unauthenticated LAN
  bind). Setting or changing the login restarts the dashboard, so the new bind
  takes effect immediately. The password is hashed and dropped from snap config.
* **Check port**: `sudo ss -ltnp | grep 9119`
* From the dashboard: Keys, Models, Channels, and **Restart Gateway** (sidebar).

## 3. Services

| Service | Default | Notes |
|---------|---------|-------|
| `dashboard` | on | Web UI, port 9119 |
| `gateway` | on | Telegram/Discord/Slack, cron scheduler, optional API server (8642) |
| `config-watcher` | on | Applies web-UI config changes (restarts the gateway) |
| `agent` | off | Headless agent |
| `acp` | off | Agent Client Protocol server |

```bash
# Toggle (enabled | disabled; gateway also accepts auto = the default, always on)
sudo snap set all-dev-hermesagent gateway-service=auto
sudo snap set all-dev-hermesagent agent-service=enabled acp-service=disabled

# Restart
sudo snap restart all-dev-hermesagent              # everything
sudo snap restart all-dev-hermesagent.gateway      # one service

snap services all-dev-hermesagent
```

The gateway starts at install and comes back after a reboot. Pin it off with
`gateway-service=disabled`.

## 4. Configuration

### Models & provider keys
```bash
sudo snap set all-dev-hermesagent model-provider=openrouter model-name=<model-id>
sudo snap set all-dev-hermesagent openrouter-api-key=sk-or-v1-...
# also: openai-api-key, anthropic-api-key, gemini-api-key, deepseek-api-key, xai-api-key
```

### Messaging
```bash
sudo snap set all-dev-hermesagent telegram-bot-token=<token>
sudo snap set all-dev-hermesagent telegram-allowed-users=<id1>,<id2>   # comma-separated
# also: discord-bot-token / discord-allowed-users, slack-bot-token / slack-app-token
```

Without an allowlist the bot denies every sender. The Telegram, Discord and
Slack libraries ship inside the snap; other opt-in backends install on first
use into `/var/snap/all-dev-hermesagent/common/lazy-packages`.

### System
```bash
sudo snap set all-dev-hermesagent log-level=info
sudo snap set all-dev-hermesagent git-user-name='Your Name' git-user-email=you@example.com
```

## 5. Monitoring & Debugging

```bash
# Environment self-check (compiler, git, layouts, browser) — exits non-zero on failure
sudo all-dev-hermesagent.sim-doctor

# Logs
sudo snap logs all-dev-hermesagent -f
sudo snap logs all-dev-hermesagent.gateway -n 100
sudo tail -f /var/snap/all-dev-hermesagent/common/logs/gateway.log   # platform detail (e.g. "✓ telegram connected")

# Gateway / platform state
sudo cat /var/snap/all-dev-hermesagent/common/gateway_state.json
```

---

## 📂 File Locations

| Path Type | Location |
|-----------|----------|
| **Hermes home** | `/var/snap/all-dev-hermesagent/common/` |
| **Secrets (.env)** | `/var/snap/all-dev-hermesagent/common/.env` |
| **Config (YAML)** | `/var/snap/all-dev-hermesagent/common/config.yaml` |
| **Agent `$HOME` / workspace** | `/var/snap/all-dev-hermesagent/common/home/` |
| **Lazy-installed packages** | `/var/snap/all-dev-hermesagent/common/lazy-packages/` |
| **Logs** | `/var/snap/all-dev-hermesagent/common/logs/` |

Everything lives under `common/`, so it survives snap refreshes.
