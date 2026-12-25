# Hermes CLI

The Hermes CLI is a full terminal user interface (TUI), not a simple web UI. It has multiline editing, slash-command autocomplete, conversation history, interrupt-and-redirect, and streaming tool output. It talks to the same agent core and shares configuration, sessions, skills, and memory with the Desktop app.

This page covers the CLI on Windows, with notes for macOS/Linux/WSL2. For the authoritative command list, see the [CLI Commands Reference](https://hermesagent.com/docs/reference/cli-commands).

> Last verified against the official docs: 2026-12-25.
> Official page: <https://hermesagent.com/docs/user-guide/cli>

## 1. Install

### Windows (native)

In PowerShell:

```powershell
iex (irm https://hermesagent.com/install.ps1)
```

No admin rights are required. The installer goes to `%LOCALAPPDATA%\hermes\` and adds `hermes` to your User PATH. Open a new terminal after it finishes.

Source-installer options use a scriptblock:

```powershell
& ([scriptblock]::Create((irm https://hermesagent.com/install.ps1))) -NonInteractive -Channel main
```

Useful parameters include `-Channel stable|main`, `-Branch NAME`, `-Commit SHA`, `-HermesHome PATH`, `-InstallDir PATH`, `-NonInteractive`, `-IncludeDesktop`, `-ShowResolvedPaths`, and `-Verbose`.

### macOS / Linux / WSL2

```bash
curl -fsSL https://hermesagent.com/install.sh | bash
```

Then reload your shell (`source ~/.bashrc` or `source ~/.zshrc`) and run `hermes`.

The source installer clones the repo, bootstraps uv, creates the Python environment, provisions tools through PM, and creates launchers. It selects the `all` Python extra, not every optional extra. If a download fails, the install still completes and prints the command to retry.

After installation:

```bash
hermes doctor       # what is missing and how to fix it
hermes model        # choose provider/model
hermes tools        # configure enabled tools
```

## 2. First run

One command gets you a model provider and the core tools:

```bash
hermes setup --portal
```

Or run `hermes` and follow the setup prompts. Then:

```bash
hermes
```

That starts an interactive session. For a single question without entering the TUI:

```bash
hermes chat -q "Hello"
```

Use `--query-file` when the prompt contains quotes, `$()`, or backticks; the file/stdin path is not shell-interpreted:

```bash
hermes chat --query-file prompt.txt
hermes chat --query-file - < prompt.txt
```

## 3. Core commands

| Command | What it does |
| --- | --- |
| `hermes` | Start an interactive session (default). |
| `hermes chat -q "TEXT"` | Single-query, non-interactive mode. |
| `hermes chat --model PROVIDER/MODEL` | Override the model for this invocation. |
| `hermes chat --provider NAME` | Force a provider (for example `nous`, `openrouter`). |
| `hermes chat --toolsets "web,terminal,skills"` | Limit toolsets for the session. |
| `hermes chat -s skill1,skill2` | Preload skills into the session prompt. |
| `hermes --resume <id-or-title>` | Resume a specific session (`-r`). |
| `hermes -c "TITLE"` | Resume by title; `--create-if-missing` creates it if absent. |
| `hermes --continue` | Resume the most recent session (`-c` bare). |
| `hermes -w` | Interactive mode in an isolated git worktree. |
| `hermes -w -z "FIX ISSUE #123"` | Single-query mode in a worktree. |
| `hermes --tui` | Launch the modern Ink TUI. |
| `hermes desktop` | Launch the native Desktop app (alias: `hermes gui`). |
| `hermes webapp` | Serve the Desktop workspace in a browser at `127.0.0.1:9120`. |
| `hermes model` | Choose the LLM provider and model. |
| `hermes tools` | Configure which tools are enabled. |
| `hermes config` | View/edit configuration (`get`, `set`, `unset`, `check`, `migrate`, `edit`). |
| `hermes mcp list` | List configured MCP servers. |
| `hermes mcp add NAME ...` | Add an MCP server. |
| `hermes mcp configure NAME` | Choose which tools from an MCP server are exposed. |
| `hermes mcp test NAME` | Probe an MCP server connection. |
| `hermes doctor` | Diagnose missing/misconfigured components. |
| `hermes update` | Update a managed source checkout. |
| `hermes uninstall` | Uninstall (preview with `--dry-run`; `--full` removes data). |

See [CLI Commands Reference](https://hermesagent.com/docs/reference/cli-commands) for every subcommand and flag.

## 4. Sessions and resume

Sessions are stored per agent. Resume by ID or title:

```bash
hermes --resume <session_id>
hermes --resume "my thread"
hermes -c "my thread" --create-if-missing
hermes --continue          # most recent
hermes --resume latest     # same as bare --continue
```

`--resume latest --in ./dir` resumes the latest session while staying in `./dir`. Long conversations are automatically summarized near context limits; the first 3 and last 20 turns are preserved when compression triggers.

## 5. Worktrees

`hermes -w` runs in a disposable git worktree under `<repo>/.worktrees/`. It is designed for parallel agents in the same repository without branch conflicts.

- A clean worktree is removed on quit unless something still needs it.
- Trees with uncommitted changes or unpushed commits are retained/archived and restorable with `hermes worktree restore <name>`.
- `hermes worktree list`, `prune`, `prune --dry-run`, and `restore` manage them.
- A startup sweep and a cron-driven sweep reclaim idle clean/merged trees; dirty or unpushed work is preserved.
- Repositories without a remote are judged against the local trunk; if there is no trunk, everything is preserved.

Use worktrees when you need parallel work; use a normal session for a single focused change.

## 6. Skills and plugins

**Skills** are reusable procedures/packages. Preload them with `-s`:

```bash
hermes chat -s codebase-inspection,github
```

Some skills can be auto-loaded every session via configuration; see the Skill Settings section of the [Configuration guide](configuration.md) and the official skills docs.

**Plugins** are installed from a repository or catalog:

```bash
hermes plugins install owner/repository --no-enable
hermes plugins list
hermes plugins enable <plugin-name>
hermes plugins disable <plugin-name>
hermes plugins update <plugin-name>
hermes plugins remove <plugin-name>
```

Portable packages remain disabled until explicitly enabled. Hermes loads portable Agent Skills and stdio MCP entries; check the plugin developer guide for the exact supported subset.

## 7. Background tasks and quiet mode

`/bg` runs a prompt in a separate background session while you keep working:

```text
/bg Analyze the logs in /var/log and summarize any errors from today
```

You get a task ID. When it finishes, the result appears as a panel. Background sessions are isolated: they do not see your current conversation history. They inherit the model, provider, toolsets, reasoning settings, and fallback model.

Quiet mode is the default: it suppresses verbose tool logging and keeps output clean. Use `hermes chat --verbose` for debug output.

## 8. Interface, keys, and personalities

The CLI has a status bar, layout styles, keybindings, and a `!` shell mode. Personalities can change the agent's voice/style; they are separate from model/provider choice. Slash commands cover session management, compression, worktrees, and more; type `/` to see autocomplete.

See the [CLI Interface](https://hermesagent.com/docs/user-guide/cli) page for the current layout, keybindings, and slash-command reference.

## 9. Updates and uninstall

- Managed source checkout: `hermes update`.
- Follow stable releases by default; `hermes update --set-channel main` follows every commit on `main`, and `--set-channel stable` returns to releases.
- `hermes update --check` reports whether the checkout is newer; it does not update.
- Uninstall: `hermes uninstall` (default can preserve config/data), `--data` (remove user data but keep package-owned code), or `--full` (everything). Review `hermes uninstall --dry-run` first; these modes are destructive.
- For a bundled/desktop-owned install, use the app's Update control or the OS/package manager, not `hermes update` on package-owned files.

See [Updating & Uninstalling](https://hermesagent.com/docs/getting-started/updating).

## 10. Windows notes

- The terminal tool runs commands through **Git Bash**, same strategy as Claude Code. This sidesteps the POSIX-vs-Windows gap.
- Hermes fixes Windows console encoding to UTF-8 at startup. If you see `?` for non-ASCII characters, check that `HERMES_DISABLE_WINDOWS_UTF8` is not set and use Windows Terminal rather than a very old `cmd.exe`.
- Packaged tools are not general-purpose host installations. An external Python process may fail to start a WindowsApps payload executable with `WinError 5`; use the package's own launcher or conventional tools for a source checkout.
- MSIX/Store desktop packages require Windows 11 22H2 or later. Windows 10 / older 11 builds use `install.ps1` or WSL2.
- See [Windows (Native)](https://hermesagent.com/docs/user-guide/windows-native) and [Windows (WSL2)](https://hermesagent.com/docs/user-guide/windows-wsl-quickstart) for the full matrix.

See also: [Desktop guide](desktop.md), [Configuration](configuration.md), [Troubleshooting](troubleshooting.md).