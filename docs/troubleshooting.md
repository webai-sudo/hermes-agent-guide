# Troubleshooting

Start with the cheap checks, then the specific symptom. If a fix requires a credential, a service, or a destructive action, stop and gather the exact error before changing anything.

> Last verified against the official docs: 2026-12-25.

## 1. First checks

Run these in the terminal for the agent/context you are using:

```bash
hermes --version
hermes doctor
hermes config check
hermes profile list
hermes doctor
```

- `hermes doctor` reports missing components, configuration problems, and storage issues.
- `hermes config check` reports missing options and stale saved selections; `hermes config migrate` adds missing options interactively.
- `hermes profile list` shows which agents exist and which gateway/alias they use.
- `hermes doctor` reports whether installed components are healthy.

If an optional MCP server is not connecting, test it directly:

```bash
hermes mcp test <name>
hermes mcp configure <name>
```

For a desktop problem, also check the app's update/log areas and confirm whether you are using a bundled package, a source build, or a Store/MSIX install — the update and uninstall paths differ.

## 2. Symptom → likely cause → fix

| Symptom | Likely cause | What to try |
| --- | --- | --- |
| `hermes: command not found` | PATH not updated in the current shell, or a different install owns the command | Open a new terminal. Run `Get-Command hermes -All` (PowerShell) or `command -v hermes`. Check `%LOCALAPPDATA%\hermes\bin` and execution aliases. Re-run the installer if needed. |
| `API key not set` | No provider credential for the selected model | Run `hermes model` or `hermes setup --portal`. Store keys in `.env`, not `config.yaml`. Use `hermes config set` for supported fields. |
| Config changed but behavior unchanged | Wrong agent/profile/home, or a CLI override | Check `hermes config get KEY`, `hermes profile list`, and the session's agent. Remember CLI args override config for that invocation. |
| Missing options after an update | Config schema advanced | `hermes config check`, then `hermes config migrate`. Keep a backup before migrating. |
| An optional MCP server does not connect | Server command/URL wrong, dependency missing, auth missing, or disabled | `hermes mcp test <name>` and `hermes mcp get <name>`. For stdio, check that `--args` comes last. Start a new session or `/reload mcp` after changes. |
| Optional MCP tools are not visible | Tool selection excludes them, server disabled, or session not reloaded | `hermes mcp configure <name>`; start a new session or `/reload mcp`. |
| An optional MCP tool call hangs or times out | Server slow or unavailable, or the timeout is too low | Check `hermes mcp test`; raise the timeout only if the server is genuinely slow. Fix the server rather than masking it. |
| Gateway not running after restart | Service/task failed, group policy, or profile mismatch | `hermes gateway status`; inspect `Hermes_Gateway` / `Hermes_Gateway_<profile>` with `schtasks /Query /TN ... /V /FO LIST`; check logs. |
| Desktop app vanished after update | Package-owned files touched, update interrupted, or source build vs bundle mismatch | Reopen/relaunch the app; check the update log. For source builds, rebuild/relaunch. Do not edit package-owned files. Use the app's Update/Danger zone for supported paths. |
| `?` or mojibake for non-ASCII | UTF-8 stdio not active / old console | Check `HERMES_DISABLE_WINDOWS_UTF8`; use Windows Terminal. This is a Windows console issue, not necessarily a model issue. |
| `WinError 5` starting a tool | External process tried to run a WindowsApps payload executable | Use the package's own launcher or conventional tools for a source checkout. Do not disable Windows security controls. |
| Browser tool launches but times out | Slow first Chromium start / provider mismatch / missing dependency | `hermes doctor`, `hermes pm doctor`, `hermes tools`; raise `browser.command_timeout` if the docs say it is the launch floor. Do not install an unrelated Playwright revision into a signed payload. |
| Session won't resume | Session ID/title wrong, wrong agent/profile, or storage issue | Check `hermes --resume` output and `hermes profile list`; use the exact ID/title. Check logs/session storage recovery docs. |
| Worktree removed but you need it | Clean/merged tree was reaped by the sweep | `hermes worktree list` and `hermes worktree restore <name>` if archived. Dirty/unpushed work should have been preserved. |
| Disk full | Hermes keeps a small emergency reserve, but the disk must be freed | Free space, then run `hermes worktree prune --emergency` if appropriate. Check `runtime.disk_reserve_mb` docs before changing it. |
| Change keeps reverting | Another process/agent/gateway rewrote it, or you edited the wrong file | Check which agent/profile is active, look for duplicate configs, and avoid hand-editing while a gateway is running. Use `hermes config set`/Desktop UI and restart/reload as documented. |

## 3. Logs

Typical locations:

- Windows: `%LOCALAPPDATA%\hermes\logs\` — `errors.log`, `gateway.log`, and install/update logs such as `logs/install.log` / `logs/update.log` depending on the install method.
- macOS/Linux: `~/.hermes/logs/`.

Logs may contain sensitive data; redact before sharing. Hermes says it auto-redacts secrets in logs, but do not assume every identifier is safe to publish. Attach the exact command, the full error, your Hermes version, install method, OS build, and the agent/profile you were using.

## 4. When to ask for help

Include:

1. `hermes --version` and the install method (Store/MSIX, source, Docker, etc.).
2. OS and build (Windows 11 22H2 vs Windows 10, etc.).
3. The exact command and the full error output.
4. `hermes doctor` / `hermes config check` output if relevant.
5. Which agent/profile and optional MCP server (if any) were involved.
6. What you changed immediately before the problem.

Do not paste API keys, tokens, session cookies, or private file contents into a public issue. Redact them first.

## 5. Quick reference

```bash
hermes doctor                 # overall diagnosis
hermes config check           # config/schema issues
hermes config migrate         # add missing options interactively
hermes doctor               # component health
hermes mcp test <name>        # probe an optional MCP server
hermes profile list           # agents/profiles
hermes update --check         # is a source checkout newer?
hermes worktree list          # audit worktrees
```

See the [CLI Commands Reference](https://hermesagent.com/docs/reference/cli-commands), [FAQ & Troubleshooting](https://hermesagent.com/docs/reference/faq), and the specific guide page for your surface.