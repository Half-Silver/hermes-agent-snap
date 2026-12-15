# Hermes Snap — Configuration Reference

All configuration is done through `snap set all-dev-hermesagent <key>=<value>`.
The configure hook routes each key to the right place automatically:
- **API keys & tokens** → `/var/snap/all-dev-hermesagent/common/.env`
- **Settings** → `/var/snap/all-dev-hermesagent/common/config.yaml`

## Quick Start

```bash
# Install
sudo snap install all-dev-hermesagent_0.12.0_amd64.snap --dangerous

# Set your API key (pick one provider)
sudo snap set all-dev-hermesagent openrouter-api-key=sk-or-your-key-here

# Set the model
sudo snap set all-dev-hermesagent model=openrouter/deepseek/deepseek-r1

# Dashboard is auto-enabled, but LAN access needs a login (see below)
sudo snap set all-dev-hermesagent dashboard-username=admin
sudo snap set all-dev-hermesagent dashboard-password='choose-a-strong-one'
# → http://<device-ip>:9119
```

---

## Web Dashboard Access

The dashboard binds **loopback only** until you give it a password. Since the
June-2026 hardening, *any* non-loopback bind requires a registered auth
provider — `--insecure` no longer bypasses it, and the dashboard exits at
startup rather than serving an unauthenticated UI on the network.

```bash
# Expose the dashboard on the LAN, behind a login (recommended)
sudo snap set all-dev-hermesagent dashboard-username=admin
sudo snap set all-dev-hermesagent dashboard-password='choose-a-strong-one'
# → http://<device-ip>:9119, sign in with those credentials
```

The plaintext password is hashed (scrypt) by the configure hook and immediately
dropped from snap config — only the hash is persisted. Setting either key
restarts an already-running dashboard so it re-binds.

| `snap set` command | Hermes config key | File |
|---|---|---|
| `sudo snap set all-dev-hermesagent dashboard-username=admin` | `HERMES_DASHBOARD_BASIC_AUTH_USERNAME` | `.env` |
| `sudo snap set all-dev-hermesagent dashboard-password=<plaintext>` | hashed → `HERMES_DASHBOARD_BASIC_AUTH_PASSWORD_HASH` | `.env` |
| `sudo snap set all-dev-hermesagent dashboard-password-hash=scrypt$...` | `HERMES_DASHBOARD_BASIC_AUTH_PASSWORD_HASH` | `.env` |
| `sudo snap set all-dev-hermesagent dashboard-session-secret=<random>` | `HERMES_DASHBOARD_BASIC_AUTH_SECRET` | `.env` (auto-generated) |
| `sudo snap set all-dev-hermesagent dashboard-host=0.0.0.0` | bind override for the dashboard daemon | — |

With no credentials set the dashboard stays on `http://127.0.0.1:9119` — reach
it with `ssh -L 9119:127.0.0.1:9119 <device>`, or run
`sudo all-dev-hermesagent.hermes dashboard --host 0.0.0.0` once interactively to
set a password through its built-in prompt.

---

## Webapp (replaces the Web Dashboard)

Upstream has deprecated the Web Dashboard in favour of the **Webapp**, the
Hermes Desktop workspace in a browser, served by the gateway itself. The snap
ships it prebuilt and turns it on by default:

```bash
# http://<device>:9120 — sign in with dashboard-username / dashboard-password
sudo snap set all-dev-hermesagent webapp=disabled        # turn it off
sudo snap set all-dev-hermesagent webapp-port=9120 webapp-host=0.0.0.0
```

It binds `0.0.0.0` only when dashboard credentials are set (otherwise
`127.0.0.1`; reach it with `ssh -L 9120:127.0.0.1:9120 <device>`). Changing
these keys restarts the gateway. The old dashboard on port 9119 keeps running
until you disable it with `dashboard-service=disabled`.

## The Simulated System

Hermes is `confinement: strict`, so it cannot see the host's filesystem, home
directory, or installed tools. Rather than punching holes in confinement, the
snap **manufactures a Linux environment** inside its own writable area and
points every tool at it. To the agent it looks like an ordinary machine.

```
/var/snap/all-dev-hermesagent/common/     ← HERMES_HOME
├── home/                                 ← $HOME
│   ├── workspace/                        ← the agent's cwd; where work happens
│   ├── .local/bin/                       ← on PATH — pip --user, uv tool
│   ├── .npm-global/bin/                  ← on PATH — npm -g
│   ├── .config .cache .local/share       ← XDG
│   ├── .gitconfig                        ← seeded identity + safe.directory
│   └── .ssh/                             ← 0700
├── tmp/                                  ← TMPDIR (disk-backed, not tmpfs)
├── run/                                  ← XDG_RUNTIME_DIR
└── usr/local/                            ← bind-mounted to /usr/local
```

**Why `common/` and not the default home.** snapd's default `$HOME` for a
daemon is `/root/snap/all-dev-hermesagent/<revision>` — revision-scoped, so
every `snap refresh` moves it and the old copy is garbage-collected. Hermes
writes agent state, SSH keys, OAuth tokens and installed packages through
`~`, so the default would silently discard the agent's accumulated world on
each upgrade. `$SNAP_COMMON` is stable across revisions.

The contract lives in one file — `snap/local/hermes-env` — sourced by the CLI,
all five daemons, and the configure hook, so they cannot drift apart.

### Bundled tools

Under strict confinement the host's binaries are invisible, so the snap ships
its own: `git`, `rg`, `ffmpeg`, `curl`, `wget`, `ssh`/`scp`, `gh`, `jq`,
`sqlite3`, `pdftotext`, `rsync`, `less`, `nano`, `file`, `patch`, `diff`,
`tree`, `unzip`/`zip`/`xz`/`bzip2`, `ps`/`pkill`, plus `node`/`npm`/`npx`,
`python3`, `uv`/`uvx`, and a full build toolchain (`gcc`, `g++`, `make`,
`cmake`, `autoconf`, `automake`, `libtool`, `pkg-config` and headers) so
native dependencies compile in place.

Installs go to writable locations that are already on `PATH`:

| Command | Lands in |
|---|---|
| `uv venv .venv && uv pip install <pkg>` | the project's own venv (**the Python path**) |
| `npm install -g <pkg>` | `~/.npm-global/` |
| `uv tool install <pkg>` | `~/.local/bin/` |
| `make install` (default prefix) | `/usr/local/` → `<snap-common>/usr/local/` |

### Installing Python packages

The snap's own Python is a **read-only virtualenv** inside the squashfs, so
`pip install` into it fails, and `pip install --user` is refused outright —
virtualenvs disable user-site installs by design. Neither is a bug in the
simulated system; it's what a venv does.

The agent installs Python packages the way a developer on a real machine does
— a venv per project, in the workspace:

```bash
uv venv .venv
uv pip install --python .venv/bin/python requests
```

That path is fully functional, including **compiling C extensions from source**
against the bundled toolchain (verified with `--no-binary :all:`). The venv also
gets a working `pip` if you install one into it. Keeping installs out of the
snap's own environment is deliberate: Hermes pins its dependencies, and
shadowing them via `PYTHONPATH` has been observed to pull incompatible versions
(e.g. `packaging 26.3` over the pinned `26.0`).

Node is unaffected — `npm install -g` writes to `~/.npm-global`, already on PATH.

### Verifying it

`hermes doctor` checks the agent; `sim-doctor` checks the environment beneath
it — it compiles and runs a binary, makes a real git commit, and confirms the
layout mounts and writable prefixes. It exits non-zero on failure, so a
deployment can gate on it.

```bash
sudo all-dev-hermesagent.sim-doctor
```

### Settings

| `snap set` command | Effect |
|---|---|
| `sudo snap set all-dev-hermesagent workspace-dir=/path` | Move the agent's working directory (e.g. onto removable-media). Restarts running daemons; `$HOME` is unaffected |
| `sudo snap set all-dev-hermesagent git-user-name='Your Name'` | Identity on commits the agent makes |
| `sudo snap set all-dev-hermesagent git-user-email=you@example.com` | Email on commits the agent makes |

### Interfaces

Auto-connected: `network`, `network-bind`. The rest need connecting once:

```bash
sudo snap connect all-dev-hermesagent:browser-support   # browser tools (CLI only — see below)
sudo snap connect all-dev-hermesagent:opengl
sudo snap connect all-dev-hermesagent:removable-media   # optional
sudo snap connect all-dev-hermesagent:ssh-keys          # optional — host SSH keys
```

**Browser tools are CLI-only.** `browser-support` is attached to the `hermes`
CLI and `sim-doctor`, never to a daemon. The Snap Store's automated review
rejects that combination outright —
`security-snap-v2_daemon_with_browser-support`, *"'daemon' should not be used
with 'browser-support'"* — and holds the revision in a manual-review queue that
cannot be self-approved. So browser tools work from
`sudo all-dev-hermesagent.hermes`, but not from the `agent`, `gateway` or
`dashboard` daemons. Do not re-add the plug to a daemon unless you are prepared
to wait on a Canonical reviewer.

Chrome itself is bundled at `$SNAP/usr/share/playwright`. `agent-browser`
ignores `PLAYWRIGHT_BROWSERS_PATH` and only probes its own cache, so
`hermes-env` symlinks `~/.agent-browser/browsers` at that staged directory on
every start — re-pointed each time, because `$SNAP` carries the revision and a
refresh would otherwise aim the link at a garbage-collected path.

Deliberately **not** plugged: `home` and `system-files`. The agent works in its
simulated world, not the host's. To give it host files, mount them under
`workspace-dir` or use `removable-media`.

### Linking against the bundled toolchain

`gcc` finds its headers through the `/usr/include` layout, but glibc's
`libc.so` is a GNU **ld script** whose `GROUP` hardcodes
`/usr/lib/<triplet>/libc_nonshared.a` — a dev file that exists only under
`$SNAP`. Nothing in `LIBRARY_PATH` can redirect a path baked into a script, so
every link failed with `ld: cannot find …/libc_nonshared.a`.

On first start `hermes-env` copies each ld script into
`<snap-common>/usr/local/lib/hermes-ldscripts/`, rewriting only the
`/usr/lib/…` references to `$SNAP/usr/lib/…` and leaving base-provided
`/lib/…` and `/lib64/…` alone, then puts that directory first in
`LIBRARY_PATH`. (`gcc --sysroot=$SNAP` is *not* a valid fix — the snap ships no
`libc.so.6` of its own.) The copies are regenerated whenever the snap revision
changes.

### What still doesn't work

Confinement genuinely blocks these, and Hermes degrades rather than crashing:

- **Docker / Podman backends** — no daemon socket is reachable. `TERMINAL_ENV`
  is pinned to `local` so the terminal tool doesn't probe for one every call.
- **`systemctl` / `loginctl` / `systemd-run`** — host service control is denied.
  Use `snap set … <service>-service=enabled|disabled` instead.
- **Host process inspection beyond `/proc`** — no `system-observe` plug.

---

## LLM Provider API Keys

| `snap set` command | Hermes config key | File |
|---|---|---|
| `sudo snap set all-dev-hermesagent openai-api-key=sk-...` | `OPENAI_API_KEY` | `.env` |
| `sudo snap set all-dev-hermesagent openai-base-url=https://...` | `OPENAI_BASE_URL` | `.env` |
| `sudo snap set all-dev-hermesagent openrouter-api-key=sk-or-...` | `OPENROUTER_API_KEY` | `.env` |
| `sudo snap set all-dev-hermesagent anthropic-api-key=sk-ant-...` | `ANTHROPIC_API_KEY` | `.env` |
| `sudo snap set all-dev-hermesagent gemini-api-key=...` | `GEMINI_API_KEY` | `.env` |
| `sudo snap set all-dev-hermesagent deepseek-api-key=...` | `DEEPSEEK_API_KEY` | `.env` |
| `sudo snap set all-dev-hermesagent xai-api-key=...` | `XAI_API_KEY` | `.env` |

## Tool API Keys

| `snap set` command | Hermes config key | File |
|---|---|---|
| `sudo snap set all-dev-hermesagent exa-api-key=...` | `EXA_API_KEY` | `.env` |
| `sudo snap set all-dev-hermesagent tavily-api-key=...` | `TAVILY_API_KEY` | `.env` |
| `sudo snap set all-dev-hermesagent firecrawl-api-key=...` | `FIRECRAWL_API_KEY` | `.env` |

## Messaging Platform Tokens

| `snap set` command | Hermes config key | File |
|---|---|---|
| `sudo snap set all-dev-hermesagent telegram-bot-token=...` | `TELEGRAM_BOT_TOKEN` | `.env` |
| `sudo snap set all-dev-hermesagent telegram-allowed-users=...` | `TELEGRAM_ALLOWED_USERS` | `.env` |
| `sudo snap set all-dev-hermesagent discord-bot-token=...` | `DISCORD_BOT_TOKEN` | `.env` |
| `sudo snap set all-dev-hermesagent discord-allowed-users=...` | `DISCORD_ALLOWED_USERS` | `.env` |
| `sudo snap set all-dev-hermesagent slack-bot-token=...` | `SLACK_BOT_TOKEN` | `.env` |
| `sudo snap set all-dev-hermesagent slack-app-token=...` | `SLACK_APP_TOKEN` | `.env` |

## OpenAI-compatible API Server

Exposes this agent as an OpenAI-compatible HTTP endpoint, so Open WebUI,
LobeChat, LibreChat, NextChat and similar frontends can use it as a backend
with the full toolset.

It is **not a separate daemon** — it runs inside the gateway process. Enabling
it therefore also brings the gateway up, even with no messaging platform
configured; `reconcile-services` treats an enabled API server exactly like a
messaging token. A key is mandatory: the gateway refuses to expose the endpoint
on `api-server-enabled` alone.

```bash
sudo snap set all-dev-hermesagent api-server-enabled=true
# key optional — one is generated if you don't supply a strong one:
sudo snap get all-dev-hermesagent api-server-key
# → http://<device>:8642/v1
```

**The key must be at least 16 characters and not a placeholder.** The gateway
refuses to start *at all* with a weak one ("a guessable key is remote code
execution") — and since the gateway also hosts the messaging platforms, one
weak key takes everything down. The configure hook therefore generates a
strong 64-char key when you enable the API server without supplying one, and
replaces a too-short key rather than persisting it.

⚠️ `API_SERVER_HOST` defaults to **0.0.0.0** — the endpoint is reachable from
the LAN as soon as it is enabled. It dispatches terminal-capable agent work, so
keep the key secret, or pin it to loopback with
`sudo snap set all-dev-hermesagent api-server-host=127.0.0.1`.

| `snap set` command | Hermes config key | File |
|---|---|---|
| `api-server-enabled=true` | `API_SERVER_ENABLED` | `.env` |
| `api-server-key=<key>` | `API_SERVER_KEY` | `.env` |
| `api-server-host=0.0.0.0` | `API_SERVER_HOST` | `.env` |
| `api-server-port=8642` | `API_SERVER_PORT` | `.env` |
| `api-server-model-name=hermes-agent` | `API_SERVER_MODEL_NAME` | `.env` |
| `api-server-cors-origins=http://localhost:3000` | `API_SERVER_CORS_ORIGINS` | `.env` |

Test it:

```bash
curl http://127.0.0.1:8642/v1/chat/completions \
  -H "Authorization: Bearer <your-key>" \
  -H "Content-Type: application/json" \
  -d '{"model":"hermes-agent","messages":[{"role":"user","content":"Hello!"}]}'
```

The same keys can be set from the dashboard's config page — the config-watcher
fingerprints them, so a web-UI change reconciles the gateway within seconds
without `snap set`.

---

## Web Chat (the dashboard's Chat tab)

The Chat tab is the Ink/React TUI driven over a PTY, so the snap ships a
prebuilt TUI bundle at `hermes_cli/tui_dist/entry.js` (the same path the Docker
and Nix builds use). Without it, Chat fails with `Chat unavailable: 1` and the
log reads "the TUI workspace is missing from this Hermes checkout" — hermes was
looking for a `ui-tui/` source tree that a packaged build never ships.

Chat also needs a configured inference provider. Set one on the **Keys** page,
or:

```bash
sudo snap set all-dev-hermesagent openrouter-api-key=sk-or-...
```

LLM keys need no restart — the agent re-reads `.env` each turn.

---

## Model & Settings

> **Not implemented:** `ollama-base-url`, `browserbase-api-key`,
> `browserbase-project-id` and `personality` were documented here historically
> but the configure hook never routed them — setting them does nothing.
> Verified against the shipped 0.18.0 hook. See `CONTROL-TOWER.md` for the
> complete list of keys that do exist.

| `snap set` command | Hermes config key | File |
|---|---|---|
| `sudo snap set all-dev-hermesagent model=openrouter/deepseek/deepseek-r1` | `model` | `config.yaml` |
| `sudo snap set all-dev-hermesagent model-provider=openrouter` | `model.provider` | `config.yaml` |
| `sudo snap set all-dev-hermesagent model-name=deepseek-r1` | `model.name` | `config.yaml` |
| `sudo snap set all-dev-hermesagent log-level=debug` | `logging.level` | `config.yaml` |

## Service Control

| `snap set` command | Effect |
|---|---|
| `sudo snap set all-dev-hermesagent dashboard-service=enabled` | Start the web dashboard (default: **enabled**) |
| `sudo snap set all-dev-hermesagent dashboard-service=disabled` | Stop the web dashboard |
| `sudo snap set all-dev-hermesagent gateway-service=auto` | **Default.** Gateway always runs and starts at boot (it also hosts the cron scheduler); restarts automatically when you add or change a messaging token or the API server (web UI or `snap set`) |
| `sudo snap set all-dev-hermesagent gateway-service=enabled` | Pin the messaging gateway on (overrides `auto`) |
| `sudo snap set all-dev-hermesagent gateway-service=disabled` | Pin the messaging gateway off (overrides `auto`) |
| `sudo snap set all-dev-hermesagent agent-service=enabled` | Start the AI agent daemon |
| `sudo snap set all-dev-hermesagent agent-service=disabled` | Stop the AI agent daemon |
| `sudo snap set all-dev-hermesagent acp-service=enabled` | Start the ACP adapter |
| `sudo snap set all-dev-hermesagent acp-service=disabled` | Stop the ACP adapter |
| `sudo snap set all-dev-hermesagent config-watcher-service=enabled` | Apply web-UI config changes automatically (default: **enabled**) |
| `sudo snap set all-dev-hermesagent config-watcher-service=disabled` | Turn off auto-apply; config then applies only on `snap set` |

### How config changes apply (headless / web-UI driven)

The dashboard writes API keys and tokens to `.env` / `config.yaml`, but a web
form cannot restart the snap's daemons. The **config-watcher** service closes
that gap: it watches the messaging-token slice of `.env` and, when it changes,
reconciles the `gateway` service via `snapctl` so the new token connects — no
SSH or `snap set` required.

- **LLM / provider keys** (OpenRouter, OpenAI, …) need no restart — a running
  gateway hot-reloads `.env` credentials on every turn.
- **Messaging tokens** (Telegram/Discord/Slack) bring the gateway up (or, when
  removed, take it down) on the next watcher tick (a few seconds).
- Setting a key via `snap set` runs the same reconcile through the configure
  hook, so both paths stay consistent.

Watch it work: `snap logs all-dev-hermesagent.config-watcher -f`

## File Locations

| Path | Contents |
|---|---|
| `/var/snap/all-dev-hermesagent/common/.env` | API keys and secrets |
| `/var/snap/all-dev-hermesagent/common/config.yaml` | Model, logging, personality settings |
| `/var/snap/all-dev-hermesagent/common/` | Full `HERMES_HOME` directory |
| `/var/snap/all-dev-hermesagent/common/home/` | The agent's `$HOME` (simulated system) |
| `/var/snap/all-dev-hermesagent/common/home/workspace/` | Where the agent works (`workspace-dir`) |
| `/var/snap/all-dev-hermesagent/common/usr/local/` | Writable `/usr/local` |
| `/snap/all-dev-hermesagent/current/` | Read-only snap installation |

## Services

| Service | Command |
|---|---|
| `snap logs all-dev-hermesagent.dashboard` | Dashboard logs |
| `snap logs all-dev-hermesagent.gateway` | Messaging gateway logs |
| `snap logs all-dev-hermesagent.agent` | Agent daemon logs |
| `snap logs all-dev-hermesagent.acp` | ACP adapter logs |
| `snap logs all-dev-hermesagent.config-watcher` | Config-watcher (auto-apply) logs |

## Example: Full Setup

```bash
# 1. Install the snap
sudo snap install all-dev-hermesagent_0.12.0_amd64.snap --dangerous

# 2. Set API key
sudo snap set all-dev-hermesagent openrouter-api-key=sk-or-v1-abc123

# 3. Set model
sudo snap set all-dev-hermesagent model=openrouter/deepseek/deepseek-r1

# 4. Dashboard is at http://<device-ip>:9119
# All further configuration is done through the dashboard UI
```
