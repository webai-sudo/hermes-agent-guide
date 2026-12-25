# Hermes Agent — Desktop & CLI Configuration Guide

A practical, plain-language guide to setting up [Hermes Agent](https://hermesagent.com) on Windows (with notes for macOS and Linux), using either the **Desktop app** or the **CLI**.

It covers installation, first run, configuration, agents/profiles, MCP servers, secrets and privacy, updates, and troubleshooting. It is a summary of the official documentation, not a replacement for it.

> **Source of truth:** the official Hermes Agent docs at <https://hermesagent.com/docs/>.
> **Last verified:** 2026-12-25.
> This is an independent guide and is not affiliated with, endorsed by, or sponsored by Nous Research or the Hermes Agent project.

## What this guide is for

- You are installing Hermes for the first time and want the short path.
- You have the Desktop app but are not sure where settings live.
- You prefer the terminal and want the core commands without reading every page.
- You want to add a model provider, create a second agent, or connect an MCP server without guessing.
- You want to know what is private, what belongs in `.env`, and what must never be committed.

It is not an exhaustive reference. For every option, the official docs are authoritative.

## Quick start (Windows)

1. **Install.** Use the Microsoft Store or the signed `.appinstaller` MSIX package (Windows 11 22H2 or later), or the PowerShell source installer if you are on Windows 10 / an older build. See [Installation](https://hermesagent.com/docs/getting-started/installation) and [Windows (Native)](https://hermesagent.com/docs/user-guide/windows-native).
2. **Run it.**
   - Desktop: open **Hermes Agent**, or run `hermes desktop` in a terminal.
   - CLI: open a new terminal and run `hermes`.
3. **Connect a model.** The first-run setup (desktop) or `hermes setup --portal` (CLI) asks you to sign in or choose a provider. A working provider is required before chats work.
4. **Make a change with the right command.** Use `hermes config set`, `hermes model`, or the Desktop settings UI. Do not hand-edit `config.yaml` and hope indentation survives.
5. **Check your work.** Run `hermes doctor` after install or after a big change.

Full paths: [Desktop guide](docs/desktop.md) · [CLI guide](docs/cli.md) · [Configuration guide](docs/configuration.md) · [Windows notes](docs/windows.md) · [Troubleshooting](docs/troubleshooting.md).

## The 10-minute version

| Goal | Do this |
| --- | --- |
| Install the Desktop app | Download from the Hermes product page, or install from the Microsoft Store / `.appinstaller` on Windows 11 22H2+. |
| Install the CLI only | Windows: `iex (irm https://hermesagent.com/install.ps1)` in PowerShell. macOS/Linux/WSL2: `curl -fsSL https://hermesagent.com/install.sh \| bash`. |
| Start chatting | Desktop: launch the app. CLI: `hermes`. |
| One-off question | `hermes chat -q "What is the capital of France?"` |
| Choose a model/provider | `hermes model` (CLI) or **Settings → Model** (Desktop). |
| Change a setting | `hermes config set KEY VALUE` (or the Desktop settings UI). |
| Add a second agent | `hermes profile create coder`, then `coder chat`. |
| Connect an MCP server | `hermes mcp add <name> ...`, then `hermes mcp configure <name>` if you need to choose tools. |
| Check for problems | `hermes doctor`, `hermes config check`, `hermes mcp list`. |
| Update | `hermes update` (source install) or the app's Update control (bundled desktop). |

## What is in this repository

| File | What it covers |
| --- | --- |
| [README.md](README.md) | This page: quick start, map, privacy rules, links. |
| [docs/desktop.md](docs/desktop.md) | The Desktop app: install, first run, workspace, settings, remote machines, updates, uninstall. |
| [docs/cli.md](docs/cli.md) | The CLI: install, sessions, resume, worktrees, skills, plugins, background tasks. |
| [docs/configuration.md](docs/configuration.md) | `config.yaml` vs `.env`, `hermes config`, profiles/agents, MCP servers, skills, security. |
| [docs/windows.md](docs/windows.md) | Windows-specific install, terminal, UTF-8, PATH, diagnostics, and common failures. |
| [docs/troubleshooting.md](docs/troubleshooting.md) | First checks and a symptom → likely cause → fix table. |
| [examples/config.example.yaml](examples/config.example.yaml) | Minimal, commented `config.yaml` example. No real keys. |
| [examples/mcp.example.yaml](examples/mcp.example.yaml) | Stdio and HTTP MCP examples with placeholders. |
| [LICENSE](LICENSE) | MIT license for this guide. |

## Privacy and secrets — read before you add a key

Hermes keeps **non-secret settings** in `config.yaml` and **secrets** in `.env` (usually `%LOCALAPPDATA%\hermes\.env` on Windows, or `~/.hermes/.env` elsewhere).

- Put API keys, tokens, passwords, and OAuth client secrets in `.env`. Use `hermes config set` when it supports the field; it routes environment-style names to `.env` and dotted settings to `config.yaml`.
- Never commit `.env`, `auth.json`, credentials, local profiles, manifests, or anything containing a real token/key. As published, this repository contains no secrets and no personal data.
- A public repository is forever. Treat every commit as public, including deleted files in history.
- Before publishing or sharing a folder, run a secret scan and check `git status` / `git diff --cached`. Remove anything sensitive before the first push.
- Hermes has approval and safety controls (dangerous-command prompts, file-write safety, MCP trust levels). They are useful, but they are not a substitute for not putting secrets in a public place.

See [Security](https://hermesagent.com/docs/user-guide/security) and [Configuration → Credentials](https://hermesagent.com/docs/user-guide/configuration#configuration-precedence) in the official docs.

## Recommended first settings

These are safe starting points, not requirements:

- Use the model/provider you already have access to. A free tier is fine for trying things.
- Keep approvals in the default **smart** mode until you understand the risk. `approvals.mode: off` disables all safety prompts — do not use it on a machine with important files.
- Keep one agent per purpose. If you need a coding agent, a research agent, and a personal assistant, create separate profiles; do not point two agents at the same Hermes home.
- Add MCP servers only for tools you actually need, and scope their tools if the server exposes a large surface.
- Back up before a big change: `hermes backup` (includes credentials) or `hermes profile export <name>` (excludes credentials).

## Documentation map

- [Installation](https://hermesagent.com/docs/getting-started/installation)
- [Hermes Desktop](https://hermesagent.com/docs/user-guide/desktop)
- [CLI Interface](https://hermesagent.com/docs/user-guide/cli)
- [Hermes Agent Configuration](https://hermesagent.com/docs/user-guide/configuration)
- [Agents: Running Multiple Agents](https://hermesagent.com/docs/user-guide/profiles)
- [MCP (Model Context Protocol)](https://hermesagent.com/docs/user-guide/features/mcp)
- [MCP Config Reference](https://hermesagent.com/docs/reference/mcp-config-reference)
- [Security](https://hermesagent.com/docs/user-guide/security)
- [Updating & Uninstalling](https://hermesagent.com/docs/getting-started/updating)
- [Windows (Native) Guide](https://hermesagent.com/docs/user-guide/windows-native)

## Contributing and corrections

If a command or setting has changed, open an issue or pull request with the official docs URL you used. Please keep this guide generic: no personal paths, tokens, keys, or machine-specific credentials.

## License

MIT — see [LICENSE](LICENSE).