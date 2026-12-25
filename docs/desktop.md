# Hermes Desktop

The Desktop app is a native application for Hermes Agent. It uses the same agent core, configuration, API keys, sessions, skills, and memory as the CLI and the gateway: anything you configure in the terminal carries over, and changes in the app show up in the CLI.

Runs on macOS (Apple Silicon), Windows, and Linux. This page focuses on Windows, with short notes for the others.

> Last verified against the official docs: 2026-12-25.
> Official page: <https://hermesagent.com/docs/user-guide/desktop>

## 1. Install

### Windows

Two supported routes:

- **Microsoft Store or `.appinstaller` MSIX** — Windows 11 22H2 (`10.0.22621.0`) or later, x64 or ARM64. The Store package and the sideloaded MSIX are separate installation owners; use the one you intend to update through.
- **PowerShell source installer** — for Windows 10, Windows 11 older than 22H2, or when you want a source checkout:

  ```powershell
  iex (irm https://hermesagent.com/install.ps1)
  ```

  No admin rights are required. It installs to `%LOCALAPPDATA%\hermes\` and adds `hermes` to your User PATH. Open a new terminal afterward.

  Installer options (scriptblock):

  ```powershell
  & ([scriptblock]::Create((irm https://hermesagent.com/install.ps1))) -NonInteractive -Channel main
  ```

  Useful parameters include `-Channel stable|main`, `-Branch NAME`, `-Commit SHA`, `-HermesHome PATH`, `-InstallDir PATH`, `-NonInteractive`, `-IncludeDesktop`, `-ShowResolvedPaths`, and `-Verbose`.

The bundled desktop app contains the agent, Python, supported dependencies, and prebuilt interfaces. First launch does not build the base runtime. Provider access and optional integrations may still need network access.

### macOS

Download the macOS package from the Hermes product page, open the DMG, and copy `Hermes Agent.app` to Applications. The desktop bundle requires macOS 13 Ventura or later on Apple Silicon (`arm64`). Intel Macs and macOS 12 or earlier use the CLI/source installer instead.

### Linux

Desktop AppImages are built on canary and opt-in `--with linux` stable releases; check the product page for the current artifact. The AppImage requires Ubuntu 22.04 / Debian 12 (`glibc 2.35+`) on x86_64, or Ubuntu 24.04 / Debian 13 (`glibc 2.39+`) on arm64, with FUSE (`libfuse2`/FUSE 3) or `--appimage-extract-and-run`. On Linux, `hermes desktop` works after a source install.

## 2. First run

With the redesigned interface (the default for new and existing installs), first run is a short setup guide, not a chat:

1. Choose appearance and optional metrics.
2. Check your model connection.
3. Choose a free model without starting a trial conversation, or connect your own provider.

A working provider is retained. Where available, you can pick the free model before any chat. The guide resumes after reload. Finishing opens an ordinary chat draft; the first message creates the conversation. Skipping leaves your current workspace intact.

To revisit setup later: **Settings → Advanced → Run again**, unless an administrator disabled it. Turning off **Redesigned interface** restores the classic conversational setup flow.

If the redesigned shell fails before Settings loads, use **Switch back to classic** on the crash screen, **Start in classic** on the boot-failure screen, open the Webapp with `?shell=classic` (the native app has no URL bar), or as a last resort set `"hermes.desktop.agentShell.v1": "false"` in `~/.hermes/ui-preferences.json`.

## 3. The workspace

The redesigned workspace is a graphical shell around the same agent. The global navigation rail gives you:

- **Chats** — sessions, pinned chats, and chats nested under agents.
- **Agent settings** — the Agents view.
- **Capabilities** — Skills, Connectors, Plugins, and Tools.
- **Library** — Artifacts.
- **Routines** — scheduled jobs.

Enabled plugins that contribute pages appear beneath Routines. The gear at the bottom opens the rest of Settings.

Key ideas:

- **Sessions** are conversations. Start a new one, pin important ones, and archive old ones to keep the list manageable.
- **Agents** are separate Hermes homes with their own config, keys, memory, sessions, skills, and gateway state. They are grouped by machine in the redesigned sidebar. Use one agent per purpose; do not point two agents at the same home.
- **Capabilities** let an agent use skills, connectors, plugins, and tools. Agent settings control which ones that agent can use. Installation and account actions target the agent and machine shown on the page; they do not silently share credentials across agents.
- **Routines** are scheduled jobs backed by Hermes cron.
- **Library / Artifacts** holds generated files and outputs.
- **Files browser**, **previews**, **terminal**, **Git review**, and **worktrees** are available in the desktop workspace, with the exact set depending on the install and machine.

The composer has model and reasoning controls above the input and attachments, with microphone and Send below. The machine status menu reports connection and inference readiness separately.

Classic mode is still available: turn off **Settings → Appearance → Redesigned interface**. You can switch back at any time; the change does not migrate, relabel, or delete agents, conversations, or pins.

## 4. Settings that matter

Desktop settings are a UI over the same `config.yaml` and `.env` as the CLI. Use the UI when you can; use `hermes config set` for scripted or terminal-only changes.

Common panes:

- **Providers / accounts / API keys** — sign in or store credentials per provider, manage custom endpoints, and test them. Credentials target the selected agent/machine, not the active chat by default.
- **Model** — choose the main model and auxiliary models (titling, summarization, compression, etc.). Switching the main provider while auxiliary tasks are pinned elsewhere triggers a warning.
- **Tools / Toolsets** — enable or disable tool groups and configure tool backends.
- **MCP servers** — add, inspect, authorize, and choose tools for MCP servers.
- **Machines** — register local and remote Hermes backends (see below).
- **Appearance** — theme, light/dark/system, density, terminal font, reasoning blocks, resume-last-chat, and related display preferences. These live in `ui-preferences.json` in the root Hermes home, not in the agent's `config.yaml`.
- **Advanced** — update behavior, keep-computer-awake, diagnostics, and danger-zone uninstall options.

Display preferences are per computer (root Hermes home), while agent-scoped settings follow the selected agent. With multiple agents, settings pages show an **Applies to** selector; it defaults to the active agent and switches back when you change the app's active agent.

## 5. Remote machines and the Webapp

### Connecting a remote backend

In Desktop: **Settings → Machines → Saved connections** (or **Add connection → Remote machine**). You can replace the app's own backend with **Primary machine → Connection mode → Remote machine**.

The add-connection editor offers:

- **Session token** (default) — paste a token for the backend.
- **Sign in** — OAuth when the backend supports it; the label becomes **Sign in with `<provider>`** after probing, or generic **Sign in** for a password-only backend.
- **SSH** — one composite `user@host:port` field.

Non-interactive attach needs both `HERMES_DESKTOP_REMOTE_URL` and `HERMES_DESKTOP_REMOTE_TOKEN`. On a single-machine setup, an agent can also point at its own backend from the agent rail (**Connect to a remote machine…**), hidden once more than one machine is registered.

### Webapp

`hermes webapp` serves the same Desktop workspace in a browser through the gateway. It turns `webapp.enabled` on if needed, builds the bundle when out of date, starts/restarts the gateway if needed, and opens a one-use sign-in link at `http://127.0.0.1:9120`.

```bash
hermes webapp
hermes -p work webapp    # named agent
```

Local sign-in uses one-use launch links (60 seconds, single use) that exchange for a tab-scoped sign-in. Keep printed links private until used. For remote access, bind behind a tunnel/reverse proxy (Tailscale Serve, Cloudflare Tunnel, or TLS reverse proxy) with a sign-in provider configured; the gateway refuses to serve the Webapp remotely until at least one provider exists. See the docs for the full remote setup.

## 6. Updates and uninstall

- **Bundled desktop:** the app checks in the background and offers a one-click update. Windows MSIX/Store updates go through the app's Update control / Windows App Installer / Microsoft Store, depending on the package.
- **Source-built desktop:** `hermes update` builds and updates the checkout; the desktop update handoff applies the built app.
- **Manual:** `hermes update` for a source install. Do not edit package-owned application files.

Uninstall from **Settings → About → Danger zone**, or from a terminal:

```bash
hermes uninstall --gui          # desktop app/data only; keep agent, config, chats
hermes uninstall               # app + agent; keep config/chats/secrets by default
hermes uninstall --full        # everything, including user data
```

Preview removal first with `hermes uninstall --gui --dry-run`. `--full` and `--data` are destructive; make a backup first. For MSIX/Store, use Windows Settings → Apps → Installed apps; for macOS, move the app to Trash.

## 7. Desktop CLI reference

```bash
hermes desktop                # launch the desktop app (alias: hermes gui)
hermes desktop --skip-build   # source builds: launch existing unpacked app
hermes desktop --build-only   # build only (used by updates)
hermes desktop --force-build  # force a full rebuild
hermes desktop --source       # launch via electron . against apps/desktop/dist (source dev)
hermes desktop --cwd PATH     # initial project directory for desktop sessions
```

For a packaged app, plain `hermes desktop` launches it. Source builds may install workspace Node dependencies and build the current OS app before launching.

## 8. Limits and notes

- The Desktop app and the backend it talks to update on separate clocks. The app updates the connected backend first, then other eligible machines, then itself.
- Separate builds (stable, canary, one-off commit builds) share Hermes agents/config/sessions under the same Hermes home but are separate applications. Back up shared data before testing a different build.
- macOS permission grants are tied to the app's code-signing identity, not its path. Local/self-signed rebuilds can re-prompt; the docs cover resetting TCC grants and `hermes desktop --setup-tcc-identity`.
- On Windows, packaged tools are not general-purpose host installations: an external Python process may fail to start a WindowsApps payload executable with `WinError 5`. Use the package's own launcher or conventional tools for a source checkout; do not disable Windows security controls to work around it.

See also: [CLI guide](cli.md), [Configuration](configuration.md), [Windows notes](windows.md), [Updating & Uninstalling](https://hermesagent.com/docs/getting-started/updating).