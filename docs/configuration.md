# Configuration

This guide covers the settings you are likely to change: where config lives, secrets, models, agents/profiles, MCP servers, skills, and safety. It is intentionally basic; the full reference is enormous, and the official docs are authoritative.

> Last verified against the official docs: 2026-12-25.
> Official page: <https://hermesagent.com/docs/user-guide/configuration>

## 1. Where things live

On Windows, the default Hermes home is usually `%LOCALAPPDATA%\hermes\`. On macOS/Linux it is `~/.hermes/`. `HERMES_HOME` can override it.

```
%LOCALAPPDATA%\hermes\
├── config.yaml      # non-secret settings (model, terminal, TTS, compression, tools, MCP)
├── .env             # secrets and environment values (API keys, tokens)
├── auth.json        # OAuth provider credentials (Nous Portal, etc.)
├── SOUL.md          # primary agent identity
├── memories\        # MEMORY.md, USER.md, and memory files
├── skills\          # agent-created/installed skills
├── cron\            # scheduled jobs
├── sessions\        # gateway sessions
└── logs\            # errors.log, gateway.log (secrets auto-redacted)
```

Profiles/agents live under `%LOCALAPPDATA%\hermes\profiles\<name>\` (or `~/.hermes/profiles/<name>/`), each with its own `config.yaml`, `.env`, `SOUL.md`, memories, sessions, skills, cron jobs, and state database. The default agent is `~/.hermes` itself.

**Never point two agent processes at the same Hermes home.** They write memory automatically and load each other's writes into their system prompts; that compounds state until it is no longer what you configured. Use separate homes for separate agents. Agents that need shared memory should use an external memory provider instead.

## 2. `config.yaml` vs `.env`

- **`config.yaml`** holds non-secret settings: model, provider base URL, terminal backend, compression, display, toolsets, MCP server definitions (without secrets).
- **`.env`** holds secrets and environment values: API keys, tokens, passwords, OAuth client secrets.

Secrets in `config.yaml` work but are discouraged. Prefer `.env`, and reference the variable from config when the format supports it (for example `${MY_TOKEN}`).

**Rule of thumb:** secrets in `.env`; everything else in `config.yaml`. When both set a non-secret value, `config.yaml` wins.

`hermes config set` routes values for you:

- An `UPPER_SNAKE` name (for example `OPENROUTER_API_KEY`) is treated as an environment variable and saved to `.env`.
- A dotted path (for example `model.default`) is written to `config.yaml`.
- Unknown paths may be written with a "did you mean" notice; check with `hermes config get` afterward.

Do not hand-edit `config.yaml` unless you know the schema and are willing to risk indentation errors. Use `hermes config set`, `hermes config edit`, or the Desktop settings UI. A stray indent can corrupt the file and break the live gateway.

## 3. The `hermes config` commands

```bash
hermes config              # view current configuration
hermes config edit         # open config.yaml in your editor
hermes config get KEY      # print a resolved value
hermes config set KEY VAL  # set a specific value (routing automatic)
hermes config unset KEY    # remove a user-set value
hermes config check        # check for missing options and stale saved selections
hermes config migrate      # interactively add missing options
```

Examples:

```bash
hermes config get model
hermes config set model anthropic/claude-opus-4
hermes config set terminal.backend docker
hermes config unset terminal.backend
hermes config set OPENROUTER_API_KEY sk-or-...   # saves to .env
```

After an update, `hermes config check` can report missing options; `hermes config migrate` adds them interactively.

## 4. Models and providers (basics)

Hermes has a main model slot and auxiliary slots for helper tasks such as titling, summarization, and compression. You can change the main model with `hermes model` or the Desktop **Settings → Model** pane.

- `hermes chat --model PROVIDER/MODEL` overrides the model for one invocation.
- `hermes chat --provider NAME` forces a provider for one invocation.
- Custom endpoints can be configured with a base URL and API key; the Desktop UI supports API modes such as Auto-detect, Chat Completions, Responses API, and Anthropic Messages.
- Local models (Ollama, LM Studio, llama.cpp) are supported; see the official Local Models page.
- Fallback providers can be configured for resilience.

Keep secrets out of `config.yaml`. If a provider needs an API key, store it in `.env` and reference it, or use the provider's OAuth sign-in where supported.

See [LLM and Model Providers](https://hermesagent.com/docs/integrations/providers) and [Fallback Providers](https://hermesagent.com/docs/user-guide/features/fallback-providers) for the full model/provider reference.

## 5. Agents/profiles

An agent is a separate Hermes home. Create one:

```bash
hermes profile create coder
coder chat
```

This creates a profile and a `coder` command alias. The new agent gets the current agent's model and (by default) shares logins/keys; it does not get sessions, state, cron, or history. Use `--no-credentials` to copy no keys and run setup afterwards.

Useful variants:

```bash
hermes profile create work --clone                 # copy config/.env/SOUL/skills/memory
hermes profile create backup --clone-all            # full snapshot (no sessions/history/cron)
hermes profile create isolated --isolated-auth      # copy auth logins once
hermes profile create bare --no-credentials         # no keys; run setup later
```

Run a specific agent:

```bash
hermes -p coder chat
hermes -p work webapp
```

Manage profiles:

```bash
hermes profile list
hermes profile export coder -o ./coder.tar.gz
hermes profile import ./coder.tar.gz --name coder
```

`--clone` copies config, `.env`, `SOUL.md`, skills, and curated memory files; it does not copy sessions/state/cron. `--clone-all` copies more but still excludes session history and state DB. `profile export` strips API keys; `profile import` restores an agent file.

An agent distribution can be a git repository that others install with `hermes profile install <repo> --alias`, but keep credentials, memories, and sessions per-machine. See the official [Agents: Running Multiple Agents](https://hermesagent.com/docs/user-guide/profiles) and [Agent Distributions](https://hermesagent.com/docs/user-guide/profile-distributions) pages.

## 6. MCP servers

MCP (Model Context Protocol) lets Hermes use tools from external servers: GitHub, databases, file systems, browser stacks, internal APIs, and more. MCP support ships with the standard install.

### Add a server

From the CLI:

```bash
hermes mcp add filesystem --command npx --args -y @modelcontextprotocol/server-filesystem /path/to/folder
hermes mcp add deepwiki --url https://mcp.deepwiki.com/mcp
hermes mcp add linear --url https://mcp.linear.app/mcp --auth oauth
```

For a stdio server, `--args` must come last. For an HTTP server that needs a bearer token, Hermes can prompt and store it in `.env` as `MCP_<NAME>_API_KEY` with only a `${VAR}` reference in `config.yaml`.

Or add it directly to `config.yaml`:

```yaml
mcp_servers:
  filesystem:
    command: npx
    args:
      - "-y"
      - "@modelcontextprotocol/server-filesystem"
      - "/path/to/folder"
    enabled: true
```

Remote HTTP example (placeholder URL):

```yaml
mcp_servers:
  example:
    url: https://mcp.example.com/mcp
    enabled: true
```

### Inspect and test

```bash
hermes mcp list
hermes mcp get <name>
hermes mcp test <name>
hermes mcp configure <name>
```

`hermes mcp add` connects, lists the server's tools, and asks whether to enable all of them or select a subset. The selection is saved in `mcp_servers.<name>.tools.include`. For large servers, use `tools.exclude` with glob patterns so tools added later stay enabled:

```yaml
mcp_servers:
  example:
    url: https://mcp.example.com/mcp
    enabled: true
    tools:
      exclude:
        - "delete_*"
        - "*_admin"
```

After adding or changing a server, start a new session or run `/reload mcp` to load it into a running session. If a server cannot be reached, Hermes can save it disabled so you can fix it and run `hermes mcp test <name>` later.

### Secrets and environment

String values in a server entry can reference environment variables with `${VAR}` or `${env:VAR}`; both resolve from the active agent's secret scope (falling back to the process environment). Put secrets in the agent's `.env`. Never paste a real token into `config.yaml` in a public repository.

See the [MCP Config Reference](https://hermesagent.com/docs/reference/mcp-config-reference) for keys such as `timeout`, `connect_timeout`, `protocol`, `trust`, `sampling`, `elicitation`, and `tools`.

### Why scoping matters

An MCP server can expose many tools. Loading all of them into every agent wastes context and can slow responses. If you run multiple agents, give each only the tools it needs:

- A planning/research agent: inspection, search, and read-only tools.
- An execution agent: edit/save/apply tools, plus the specific generation tools it owns.
- An auditor: read-only inspection and verification tools.
- A monitor: state/health/console tools.

This is a configuration choice, not a security boundary by itself; pair it with `trust` and approval settings. See the [MCP](https://hermesagent.com/docs/user-guide/features/mcp) page.

## 7. Skills

Skills are reusable procedures. They can be installed from the catalog, the Hermes Marketplace, or a repository, and preloaded into a session with `hermes chat -s skill1,skill2`. Some skills can be auto-loaded every session through configuration.

Manage them in Desktop **Capabilities → Skills**, or with the CLI skills commands. Keep skills scoped to what the agent needs; a large skill index adds context to every session.

## 8. Safety and approvals

Hermes has a defense-in-depth security model, including dangerous-command approval, file-write safety, container isolation, MCP credential filtering, context-file scanning, and cross-session isolation.

The main approval setting is `approvals.mode`:

```yaml
approvals:
  mode: smart    # smart | manual | off
  timeout: 300
```

- `smart` (default) uses an auxiliary model to assess risk; low-risk commands may be auto-approved for that command only, dangerous ones are denied, and uncertain cases prompt.
- `manual` always prompts for dangerous commands.
- `off` disables all approval checks (equivalent to `--yolo`). Use only in trusted environments such as isolated CI/containers.

YOLO mode bypasses approval prompts for the current session via `hermes --yolo`, `/yolo`, or `HERMES_YOLO_MODE=1`. It is a deliberate bypass, not a default.

MCP servers can be marked `trust: untrusted`; every tool call then requires approval, and self-declared read-only hints are ignored for that purpose. `trust: full` is the default.

Before exposing an agent to messaging platforms or automation, review allowlists, approval modes for cron/single-query/unattended runs, and who can approve requests. See [Security](https://hermesagent.com/docs/user-guide/security).

## 9. Backups and moving machines

- `hermes backup` creates a full archive including credentials, excluding downloaded runtimes, dependency environments, caches, and browser profiles. Review the skipped-file report before deleting source data.
- `hermes profile export <name>` packs one agent without credentials.
- `hermes profile import <file> --name <name>` restores an agent file.
- Moving to a new machine? Back up first, then install and restore. For a distribution repo, keep credentials/memories/sessions per-machine.

See [Backup & Transfer](https://hermesagent.com/docs/user-guide/backup-and-transfer) and [Updating & Uninstalling](https://hermesagent.com/docs/getting-started/updating).

## 10. Minimal example

See [examples/config.example.yaml](../examples/config.example.yaml). It is a starting point, not a complete config; comments mark what to change and what not to put in the file.

See also: [Desktop](desktop.md), [CLI](cli.md), [Windows](windows.md), [Troubleshooting](troubleshooting.md).