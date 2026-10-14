# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

This is **`hermes-agent-snap`** — a fork of [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) (tracked as the `upstream` remote) whose added purpose is to **package Hermes Agent as a strictly-confined Snap (`all-dev-hermesagent`)** for Ubuntu Core devices.

So there are two hats here:
- **Upstream Hermes development** — the Python agent itself (`run_agent.py`, `cli.py`, `tools/`, `gateway/`, …). Periodically merged from `upstream/main`.
- **Snap/deployment packaging** — `snap/` and the `SNAP-CONFIG.md` / `NUC-DEPLOYMENT-LOG.md` docs. This is the fork's reason to exist and is **not** in upstream.

Note `pyproject.toml` tracks upstream while the snap (`snap/snapcraft.yaml`) versions independently — currently `0.19.0`. GitHub workflows are disabled in this fork (see `.github/workflows-disabled/`); CI does not run here, so run checks locally.

## Read AGENTS.md first

`AGENTS.md` (~45KB, kept current) is the canonical, detailed development guide for the *agent codebase*: AIAgent loop, CLI/TUI architecture, adding tools/commands/config, toolsets, plugins, skills, delegation, curator, cron, kanban, profiles, and a long list of known pitfalls. **Do not duplicate it here — read it.** This file covers only the essential commands, the few rules you can't afford to miss, and the snap-packaging layer that AGENTS.md doesn't mention.

## Commands

```bash
# Setup (one-shot): installs uv, makes .venv, installs .[all], symlinks ~/.local/bin/hermes
./setup-hermes.sh
# Manual equivalent:
uv venv .venv --python 3.11 && source .venv/bin/activate && uv pip install -e ".[all,dev]"

# Tests — ALWAYS via the wrapper, NEVER raw `pytest` (see below)
scripts/run_tests.sh                                   # full suite, CI-parity
scripts/run_tests.sh tests/gateway/                    # one directory
scripts/run_tests.sh tests/agent/test_foo.py::test_x   # one test
scripts/run_tests.sh -v --tb=long                      # pass-through pytest flags

# Lint / typecheck (workflows are disabled, so run these yourself)
ruff check .        # only PLW1514 (unspecified-encoding) is enabled — see [tool.ruff.lint] in pyproject.toml
ty check            # type checker (astral `ty`), config under [tool.ty.*]

# Run the agent
hermes              # interactive CLI (prompt_toolkit)
hermes --tui        # Ink/React TUI (or HERMES_TUI=1)
hermes gateway start
hermes doctor       # diagnostics

# TUI dev (ui-tui/ — Ink/React)
cd ui-tui && npm install && npm run dev    # also: build, type-check, lint, fmt, test

# Web dashboard SPA (web/ — built into hermes_cli/web_dist at package time)
cd web && npm install && npm run dev
```

### Test runner is mandatory — do not call `pytest` directly

`scripts/run_tests.sh` enforces hermetic parity with CI: it unsets all credential-shaped env vars (`*_API_KEY`, `*_TOKEN`, …) and `HERMES_*` behavioral vars, pins `TZ=UTC` / `LANG=C.UTF-8` / `PYTHONHASHSEED=0`, and uses **4 xdist workers** (not `-n auto`). Raw `pytest` on a many-core dev machine with API keys set diverges from CI in ways that have repeatedly caused "works locally, fails in CI" (and the reverse). `tests/conftest.py` also redirects `HERMES_HOME` to a temp dir per test — never hardcode `~/.hermes/` in tests. Run the full suite before pushing.

## Architecture (big picture)

Python 3.11+. Entry points (`pyproject.toml [project.scripts]`): `hermes` → `hermes_cli.main:main`, `hermes-agent` → `run_agent:main`, `hermes-acp` → `acp_adapter.entry:main`.

Import/dependency chain (load-bearing):
```
tools/registry.py            # no deps; imported by every tool file
  ↑ tools/*.py               # each self-registers via registry.register() at import
  ↑ model_tools.py           # triggers tool discovery + plugin discovery; handle_function_call()
  ↑ run_agent.py / cli.py / batch_runner.py
```

- `run_agent.py` — `AIAgent`, the synchronous conversation loop (`run_conversation()`). Messages use OpenAI chat format.
- `model_tools.py` — tool orchestration and dispatch. Importing it is also what runs `discover_plugins()`.
- `toolsets.py` — `TOOLSETS` dict + `_HERMES_CORE_TOOLS`. A registered tool is only *exposed to an agent* if its name appears in a toolset.
- `cli.py` — `HermesCLI` interactive orchestrator; `hermes_cli/commands.py` is the single `COMMAND_REGISTRY` that every surface (CLI, gateway, Telegram, Slack, autocomplete, help) derives from.
- `gateway/` — single multi-platform messaging process (`run.py` + `platforms/`).
- `ui-tui/` (Ink/React) ↔ `tui_gateway/` (Python JSON-RPC over stdio) — the TUI; the `hermes dashboard` web chat embeds this same TUI over a PTY, it is not a rewrite.

## Rules you can't afford to miss

These are the highest-consequence items from AGENTS.md — read it for the rest.

- **Profile-safe paths.** Never hardcode `~/.hermes` or `Path.home() / ".hermes"`. Use `get_hermes_home()` (code paths) and `display_hermes_home()` (user-facing strings) from `hermes_constants`. Hardcoding breaks the multi-profile / multi-`HERMES_HOME` model. In the snap, `HERMES_HOME` lives under `/var/snap/all-dev-hermesagent/common/`, so this matters in production.
- **Don't break prompt caching.** Never alter past context, change toolsets, or rebuild the system prompt mid-conversation. Cache-mutating slash commands default to deferred invalidation with an opt-in `--now`.
- **Plugins must not modify core files** (`run_agent.py`, `cli.py`, `gateway/run.py`, `hermes_cli/main.py`). Extend the generic plugin surface instead. New custom tools go through the plugin route (`~/.hermes/plugins/`), not by editing `tools/`/`toolsets.py` — the built-in route is only for tools genuinely contributed to core.
- **All tool handlers return a JSON string.**
- When merging from `upstream`, beware stale squash-merges silently reverting fixes, and re-verify the snap layer still builds (the upstream merge won't touch `snap/`, but version/structure drift can).

## Snap packaging (this fork's layer)

The snap is named **`all-dev-hermesagent`**, `confinement: strict`, `base: core24`. Built with snapcraft from `snap/snapcraft.yaml`.

Parts: `web-frontend` (builds `web/` → `hermes_cli/web_dist`), `hermes` (Python `.[all,messaging]` + `uv` + the staged CLI and build toolchain — see *The simulated system* below), `browser-tools` (the **Node runtime**, `agent-browser`, Playwright/Camoufox libs), and `wrappers` (`hermes-wrapper`, `hermes-env`, `config-watcher`, `reconcile-services`, `hermes-sim-doctor`).

`browser-tools` fetches and stages Node explicitly rather than using `plugin: npm` + `npm-include-node`. That combination is a trap: `override-build` **replaces** the plugin's build step, including the one that stages the Node runtime, so the snap shipped no `node`/`npm`/`npx` at all through 0.14.0 and every browser tool was dead. Any `npm install -g` in a part must pass `--prefix "$CRAFT_PART_INSTALL"` or it installs onto the build host instead of into the snap.

Snap apps/daemons (all `install-mode: disable` except the `hermes` CLI, `gateway`, `config-watcher` and `sim-doctor`): `agent`, `acp`, `dashboard` (web UI on **port 9119**), `gateway`, `config-watcher`, and `sim-doctor` (environment self-check). Hooks: `configure` and `install` only.

**There is no Control Tower integration as of 0.16.0 — the CT engine plugin is deprecated.** Removed: the bundled `ct-engine` app, the `all-snap-plugin` part, the `ct-engine-bin`/`ct-engine-ipc` content plugs, the `ct-client` hook calls, the `pre-refresh`/`post-refresh`/`remove` hooks (they existed only to call it), the `ct-*` snap config defaults, and `plugin.yaml` / `CONTROL-TOWER.md`. Dropping the part also removed this snap's build-time dependency on a sibling `../all_snap_plugin` checkout. Don't reintroduce any of it.

### Two things a packaged build must ship that a checkout gets for free

- **The TUI bundle.** The dashboard's Chat tab is the Ink/React TUI over a PTY. A wheel never ships `ui-tui/`, so `web-frontend` builds it and stages `hermes_cli/tui_dist/entry.js` (what `_find_bundled_tui()` probes; `scripts/build.mjs` emits one self-contained file). Miss it and Chat dies with `Chat unavailable: 1`.
- **Messaging libraries.** Upstream moved Telegram/Discord/Slack out of `[all]` into `tools/lazy_deps.py` (pip-installed on first use). `$SNAP` is read-only, so that install fails and the gateway reports the library missing — hence `.[all,messaging]`. Every other lazy backend is redirected by `hermes-env` (`HERMES_DISABLE_LAZY_INSTALLS=1` + `HERMES_LAZY_INSTALL_TARGET=$SNAP_COMMON/lazy-packages`, mirroring the Docker image). After an upstream merge, check that `[all]` hasn't shed anything else the snap's config exposes.
- **The API server is not a daemon.** `API_SERVER_ENABLED` runs an OpenAI-compatible endpoint (default port 8642) *inside the gateway process*. So enabling it must also start the gateway — `reconcile-services` treats it like a messaging token, and `config-watcher` fingerprints the `API_SERVER_*` keys so a web-UI change takes effect.

The one deliberate patch to upstream Python is `_dispatch_via_snapctl_if_snap()` in `hermes_cli/gateway.py`: snapd owns the gateway daemon, so `hermes gateway start|stop|restart` must dispatch through `snapctl`. Without it the dashboard's gateway buttons fall through to a linger fallback advising `sudo loginctl enable-linger root` — wrong for a snap and impossible under confinement. Re-apply it after an upstream merge.

### The simulated system — `snap/local/hermes-env`

Hermes assumes an ordinary Linux box (it shells out to git/bash/ssh/uv/npm, writes through `~`, compiles native deps). Strict confinement provides none of that, so **`snap/local/hermes-env` manufactures one inside `$SNAP_COMMON`** and is sourced by the wrapper, every daemon, the install hook and the configure hook. It is the single definition of `HOME`, the workspace, XDG dirs, `PATH`, the TLS bundle, and the git/pip/npm/uv/compiler configuration — change it there, not in the wrapper.

Two rules that are easy to get wrong:

- **`HOME` must stay under `$SNAP_COMMON`.** snapd's default (`$SNAP_USER_DATA` = `/root/snap/all-dev-hermesagent/<revision>`) is revision-scoped and garbage-collected on refresh, which silently discards agent state, SSH keys, OAuth tokens and installed packages. `HERMES_HOME` stays at `$SNAP_COMMON` itself (not `$HOME`) — deployed devices already have `.env`/`config.yaml` there.
- **Layouts cannot target `/home`, `/root`, `/tmp` or `/var/snap`.** That's why the simulated home is env-driven rather than bind-mounted. Layouts are used only for paths compiled into binaries: `/usr/lib/git-core`, `/usr/lib/gcc`, `/usr/include`, and a writable `/usr/local` → `$SNAP_COMMON/usr/local`.

Anything the agent shells out to must be a `stage-package` — under confinement the host's copies are invisible. Grep for new `shutil.which("…")` call sites after an upstream merge. `sudo all-dev-hermesagent.sim-doctor` verifies the whole layer functionally (compiles a binary, makes a git commit, checks the layout mounts) and exits non-zero on failure.

**Configuration is done with `snap set all-dev-hermesagent <key>=<value>`** — the `configure` hook routes each key to either `/var/snap/all-dev-hermesagent/common/.env` (API keys/tokens) or `.../config.yaml` (settings). The key→destination mapping is documented in `SNAP-CONFIG.md`. Service toggles: `dashboard-service` / `gateway-service` / `agent-service` / `acp-service` = `enabled`|`disabled`. `gateway-service` defaults to `auto`, which means always on and enabled at boot (the gateway also hosts the cron scheduler); `reconcile-services` and the snapctl dispatch both `start --enable`, since a bare `restart` leaves a disabled daemon off after reboot. The dashboard binds `0.0.0.0` only when a login is set (upstream refuses an unauthenticated non-loopback bind); the configure hook restarts it when the credentials change.

See `NUC-DEPLOYMENT-LOG.md` for the deploy/connect/verify command sequence used on the target device (Basil-nuc).
