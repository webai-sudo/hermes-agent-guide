# Windows (Native) Notes

Hermes runs natively on Windows 10 and Windows 11 — no WSL, no Cygwin, no Docker required for the base CLI. This page covers the Windows-specific install, terminal, encoding, PATH, and diagnostics. For the full feature matrix and edge cases, see the official [Windows (Native) Guide](https://hermesagent.com/docs/user-guide/windows-native).

> Last verified against the official docs: 2026-12-25.

## 1. Requirements and install

- **Windows 11 22H2 or later (`10.0.22621.0`)** for the Microsoft Store / `.appinstaller` MSIX desktop bundle, x64 or ARM64.
- **Windows 10**, or Windows 11 earlier than 22H2: use the PowerShell source installer (`install.ps1`) or WSL2. MSIX packages do not support Windows 10.
- Source installer (PowerShell, no admin rights):

  ```powershell
  iex (irm https://hermesagent.com/install.ps1)
  ```

  It installs to `%LOCALAPPDATA%\hermes\` and adds `hermes` to your User PATH. Open a new terminal afterward.

- Desktop-only install from the Microsoft Store or a downloaded `.appinstaller` requires Windows 11 22H2+. The MSIX package includes Python, Node, supported dependencies, and prebuilt interfaces; it does not clone a checkout or build the base runtime on first launch.

### Install layout

| Method | Code location | CLI entry point | Default user data |
| --- | --- | --- | --- |
| Windows source script | `%LOCALAPPDATA%\hermes\hermes-agent\` | `%LOCALAPPDATA%\hermes\bin\` | `%LOCALAPPDATA%\hermes\` |
| Desktop bundle (MSIX/Store) | Inside the installed app package | Packaged launchers / execution aliases | Platform default Hermes data directory |

`HERMES_HOME` selects user data. Windows installer options include `-HermesHome PATH` and `-InstallDir PATH`.

## 2. How Hermes runs shell commands

The terminal tool runs commands through **Git Bash**, the same strategy Claude Code uses. This sidesteps the POSIX-vs-Windows gap without rewriting every tool.

`pm.shell()` owns Bash resolution: it checks the Git package recorded in PM facts, then the provisioned `PATH`, and prefers a conventional Git for Windows installation when a PATH candidate belongs to a WindowsApps package.

Packaged tools are not general-purpose host installations. An external Python process can fail to start a WindowsApps payload executable with `WinError 5`. Use the package's own launcher, or use conventional tools for a source checkout. Do not disable Windows security controls to work around that boundary.

The current installer does not set `HERMES_GIT_BASH_PATH`. MinGit is not a replacement for Git for Windows with Bash.

## 3. UTF-8 console

Python's default stdio on Windows uses the console code page (often cp1252/cp437). Hermes output contains Unicode, so without intervention you can get `UnicodeEncodeError: 'charmap' codec can't encode character...`.

Hermes calls `configure_windows_stdio()` early in every entry point. It:

1. Flips the console code page to CP_UTF8 (65001) via `kernel32.SetConsoleCP` / `SetConsoleOutputCP`.
2. Reconfigures `sys.stdout`/`stderr`/`stdin` to UTF-8 with `errors='replace'`.
3. Sets `PYTHONIOENCODING=utf-8` and `PYTHONUTF8=1` (via `setdefault`, so explicit values win) for child Python processes.
4. Sets `EDITOR=notepad` if neither `EDITOR` nor `VISUAL` is set.

It is idempotent and a no-op on non-Windows. To opt out, set `HERMES_DISABLE_WINDOWS_UTF8=1`; that is for bisecting encoding bugs, not normal use.

If Chinese/Japanese/Arabic characters show as `?` in the CLI, check that `HERMES_DISABLE_WINDOWS_UTF8` is not set. If it is empty and the problem persists, the console host may be very old `cmd.exe`; switch to Windows Terminal.

## 4. PATH and execution aliases

The source installer adds `%LOCALAPPDATA%\hermes\bin` to User PATH. Open a new terminal after installing.

For MSIX/Store desktop packages, the execution aliases expose `hermes`, `hermes-agent`, and `hermes-acp`. If another installation shadows an alias, inspect:

```powershell
Get-Command hermes -All
```

Windows Settings → Apps → Advanced app settings → App execution aliases controls the aliases.

To diagnose an unexpected short Windows path, use the installer's `-ShowResolvedPaths` first.

## 5. Dependency and tool checks

```powershell
hermes doctor
hermes pm doctor
hermes pm install
```

PM owns managed tools. Feature code asks PM for the package it needs (for example `cua-driver` for Computer Use) instead of re-running the installer. Already installed tools are reused from PM's recorded state; a missing optional tool is fetched on demand only when `security.allow_lazy_installs` permits it.

`hermes doctor` reports installation provenance and storage problems. `hermes pm doctor` checks PM's tool store. Use `hermes tools` to inspect the selected browser provider.

If the browser tool launches but tools time out, run both doctor commands and give a slow first Chromium start more time with `browser.command_timeout` (the launch timeout floor, in seconds). Do not install an unrelated Playwright revision into a signed app payload.

## 6. Gateway service and startup

The gateway can be installed as a startup task. Check it with:

```powershell
hermes gateway status
schtasks /Query /TN Hermes_Gateway /V /FO LIST
```

Use `Hermes_Gateway_<profile>` for a named agent. If the task is registered but not running, group policy may be blocking `ONLOGON` triggers. The Startup-folder fallback engages automatically only when `schtasks` itself fails to register the task; there is no environment variable or flag to force it.

Stop/disable the service before a manual uninstall if it is registered:

```bash
hermes gateway stop
# Windows service management via the Hermes commands; the docs cover the rest.
```

## 7. Common Windows issues

| Symptom | Likely cause / fix |
| --- | --- |
| `hermes: command not found` | Open a new terminal after install, or check User PATH. Reopen the terminal; PATH changes do not apply to already-open shells. |
| `?` or mojibake for non-ASCII | UTF-8 stdio did not activate. Check `HERMES_DISABLE_WINDOWS_UTF8`; use Windows Terminal. |
| `WinError 5` starting a packaged tool | The external process tried to run a WindowsApps payload executable. Use the package launcher or a conventional source-checkout tool; do not disable security controls. |
| Desktop app disappeared after `hermes update` | Check the desktop update log and the app's Update/Danger zone. For source builds, rebuilding/relaunching may be required; see the desktop troubleshooting section. |
| Gateway not running after restart | Check `hermes gateway status` and the `Hermes_Gateway` task. Look for group-policy blocking of `ONLOGON`. |
| Browser tool times out | Run `hermes doctor` and `hermes pm doctor`; check `browser.command_timeout`; do not mix Playwright revisions into a signed payload. |
| Config change did not take effect | You may have edited the wrong profile/home. Check `hermes config get`, `hermes profile list`, and which agent/terminal cwd you are in. |
| `WinError 5` or permission denied on a path | The path may be under a protected location or a WindowsApps package. Use a user-writable directory such as `%USERPROFILE%` or `D:\...`; do not move work into `C:\Windows` or Program Files. |

## 8. WSL2

If you prefer POSIX semantics or a Linux-style terminal pane, use WSL2 instead. Native Hermes data lives under `%LOCALAPPDATA%\hermes`; WSL data lives under `~/.hermes`. They coexist, but they are separate homes — do not expect the same sessions or config to appear in both. See the [Windows (WSL2) Guide](https://hermesagent.com/docs/user-guide/windows-wsl-quickstart).

## 9. Uninstalling

- MSIX/Store: Windows Settings → Apps → Installed apps.
- Source: `hermes uninstall`, `--data`, or `--full`; preview with `--dry-run`.
- Desktop-only: `hermes uninstall --gui`.
- Back up first. `--full` removes user data; these modes are destructive.

See [Updating & Uninstalling](https://hermesagent.com/docs/getting-started/updating) and [Troubleshooting](troubleshooting.md).