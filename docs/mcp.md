# MCP mode

`tper mcp` turns the CLI into a [Model Context Protocol](https://modelcontextprotocol.io/) server, so an AI application can call it as a set of tools, without a shell. It works with Claude Code, Claude Desktop, OpenAI Codex, Google Antigravity, Gemini CLI, Cursor, VS Code and any other client that starts local (stdio) servers.

To reach it from claude.ai, ChatGPT or another computer, run it on a server: see [mcp-remote.md](mcp-remote.md).

- [CLI or MCP?](#cli-or-mcp)
- [Install](#install)
- [Connect a client](#connect-a-client): [Claude Code](#claude-code) · [Claude Desktop](#claude-desktop) · [OpenAI Codex](#openai-codex) · [Google Antigravity](#google-antigravity) · [Gemini CLI](#gemini-cli) · [Cursor, VS Code, others](#cursor-vs-code-and-others)
- [Tools](#tools)
- [How it works](#how-it-works)
- [Safety](#safety)
- [Troubleshooting](#troubleshooting)

## CLI or MCP?

Both run the same code with the same rules. Pick one per agent: with both, the model sees the same thing twice.

| | CLI + [skill](../skills/tper/SKILL.md) | MCP |
|---|---|---|
| Needs | an agent that can run shell commands | an MCP client; no shell |
| Good for | coding agents, scripts, pipes, files | desktop apps, agents without a shell, per-tool approval |
| Context cost | none until used | the tool list (about 4,200 tokens), unless the client loads tools on demand |
| Coverage | every command | the commands [listed below](#tools) |

## Install

MCP mode needs Python 3.11+ and the `mcp` extra. It is available in versions later than 0.2.2.

```bash
pipx install --force "tper-cli[mcp]"        # or: uv tool install --force "tper-cli[mcp]"
# development version:
pipx install --force "tper-cli[mcp] @ git+https://github.com/lore2601/tper-cli"
```

No login is needed. Only complaints need your details, which you type yourself in a terminal: `tper claim profile init` (see [claims.md](claims.md)).

Check that it works:

```bash
tper mcp --list-tools      # prints the tools as JSON and exits
```

There is nothing to keep running: the client starts `tper mcp` when it needs it and stops it afterwards.

**Use the full path if the client does not find the command.** Desktop applications often do not see the `PATH` of your terminal. Run `which tper` (Windows: `where tper`) and use the result, for example `/home/you/.local/bin/tper`, wherever the examples below say `tper`.

## Connect a client

### Claude Code

```bash
claude mcp add --scope user tper -- tper mcp
claude mcp list             # should say: Connected
```

`--scope user` makes it available in all your projects; leave it out for the current project only. To share it with a team, use `--scope project`, which writes `.mcp.json` in the repository:

```json
{
  "mcpServers": {
    "tper": { "command": "tper", "args": ["mcp"] }
  }
}
```

In a session, `/mcp` shows the server and its tools. Permission rules use the name `mcp__tper__<tool>`. In `.claude/settings.json`:

```json
{
  "permissions": {
    "allow": [
      "mcp__tper__tper_bus_arrivals",
      "mcp__tper__tper_rail_board",
      "mcp__tper__tper_rail_train",
      "mcp__tper__tper_fare_quote",
      "mcp__tper__tper_news"
    ],
    "ask": [
      "mcp__tper__tper_claim_file"
    ]
  }
}
```

### Claude Desktop

Open *Settings → Developer → Edit Config*, which opens `claude_desktop_config.json`, and add:

```json
{
  "mcpServers": {
    "tper": { "command": "/full/path/to/tper", "args": ["mcp"] }
  }
}
```

Then quit and reopen the application.

### OpenAI Codex

```bash
codex mcp add tper -- tper mcp
codex mcp list
```

This writes `~/.codex/config.toml`, which the Codex CLI, its IDE extension and the ChatGPT desktop app share. Edit that file for more control:

```toml
[mcp_servers.tper]
command = "tper"
args = ["mcp"]
tool_timeout_sec = 150        # Codex gives up after 60 seconds by default

[mcp_servers.tper.tools.tper_claim_file]
approval_mode = "prompt"      # always ask before this one
```

`enabled_tools` and `disabled_tools` (lists of tool names) choose what the model sees. A trusted project can have its own `.codex/config.toml`. Reference: [Codex MCP documentation](https://learn.chatgpt.com/docs/extend/mcp).

ChatGPT on the web only connects to remote servers over HTTP: see [mcp-remote.md](mcp-remote.md). In the local mode the complaint profile stays on your computer.

### Google Antigravity

Add the server to `~/.gemini/config/mcp_config.json` (all projects) or to `.agents/mcp_config.json` in a workspace:

```json
{
  "mcpServers": {
    "tper": { "command": "/full/path/to/tper", "args": ["mcp"] }
  }
}
```

The location has changed between versions (older ones used `~/.gemini/antigravity/mcp_config.json`). To be sure you edit the right file, open it from the application's MCP servers page (*View raw config*). Then refresh the server list there. `disabledTools` (a list of tool names) hides tools from the agent. Reference: [Antigravity MCP documentation](https://antigravity.google/docs/mcp/).

### Gemini CLI

```bash
gemini mcp add -s user tper tper mcp
gemini mcp list
```

This writes `~/.gemini/settings.json`. Gemini CLI does not start MCP servers in folders you have not marked as trusted: the server then shows as *Disabled*. Do not use `--trust`: it skips every confirmation.

### Cursor, VS Code and others

- **Cursor:** `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project), with the same `mcpServers` block as Claude Desktop.
- **VS Code:** `.vscode/mcp.json`; the top-level key is `servers`:

  ```json
  {
    "servers": {
      "tper": { "type": "stdio", "command": "tper", "args": ["mcp"] }
    }
  }
  ```
- **Anything else:** a stdio server, with command `tper` and argument `mcp`.

## Tools

| Tool | Command | Access | What it does |
|---|---|---|---|
| `tper_bus_arrivals` | `bus arrivals` | read | Next buses at STOP: a stop code (4476) or a name that identifies one stop. |
| `tper_bus_stops_search` | `bus stops search` | read | Find stops by name or address, tolerant to accents and small typos. |
| `tper_bus_stops_near` | `bus stops near` | read | Stops within RADIUS metres of a point (LAT LON in decimal degrees). |
| `tper_bus_stops_get` | `bus stops get` | read | Details of one stop: position, fare zone and the lines that serve it. |
| `tper_bus_lines` | `bus lines` | read | List the bus lines in the open data. |
| `tper_bus_line` | `bus line` | read | Stops served by LINE. |
| `tper_rail_board` | `rail board` | read | Live departures (or arrivals) of a station, with delay and platform (RFI). |
| `tper_rail_train` | `rail train` | read | Follow a train by number: delay, platform and next stops, from live station boards. |
| `tper_rail_alerts` | `rail alerts` | read | Disruptions and works on the railway, from Trenitalia's public notices page. |
| `tper_rail_stations` | `rail stations` | read | Railway stations with their fare zone (TPER open data), or RFI board names with --rfi. |
| `tper_rail_lines` | `rail lines` | read | The railway lines on the TPER fare network (FER lines). |
| `tper_fare_quote` | `fare quote` | read | Every ticket and pass that fits a trip, with prices. |
| `tper_fare_compare` | `fare compare` | read | Which is cheaper for your usage: single tickets, carnets, monthly or annual pass? |
| `tper_fare_zones` | `fare zones` | read | How many fare zones a trip crosses (asks TPER's official zone calculator). |
| `tper_fare_places` | `fare places` | read | Find a place by name: the names `fare zones/quote --from/--to` understand. |
| `tper_fare_list` | `fare list` | read | The whole price list, filtered. |
| `tper_news` | `news` | read | Latest TPER news: diversions, timetable changes, strikes, offers. |
| `tper_claim_file` | `claim file` | **write** | Send a complaint. |
| `tper_claim_history` | `claim history` | read | Complaints sent from this computer (kept locally). |
| `tper_claim_check` | `claim check` | read | Check that the TPER complaint form is reachable and still has the expected fields. |
| `tper_doctor` | `doctor` | read | Check the local setup and, unless --offline, every online service the CLI uses. |

Tool parameters are the options of the command without dashes: `--dry-run` is `dry_run`. Every tool also accepts `fields`, a comma-separated list of the output fields to keep. `tper mcp --list-tools` prints the complete schemas.

Left out on purpose:

| Command | Why |
|---|---|
| `claim profile delete` | personal data, for the user only |
| `claim profile init` | personal data, typed by the user only |
| `claim profile path` | personal data, for the user only |
| `claim profile show` | personal data, for the user only |
| `config init` | writes the local configuration |
| `config show` | local setup |
| `data clear` | local maintenance |
| `data status` | local maintenance |
| `data update` | local maintenance: the data is downloaded when needed |

A complaint text is passed as `text`, not as a file.

## How it works

```
client (Claude, Codex, ...)  ──stdio, JSON-RPC──▶  tper mcp  ──child process──▶  tper --format json <command>
```

- The tool list is generated from the commands themselves, so names, types, defaults and help always match the CLI. Which commands become tools is an explicit list in [`mcp_tools.py`](../src/tper_cli/mcp_tools.py).
- Each call runs the real CLI in a child process and returns its JSON. Configuration, policy, validation and stored login are the ones you already use in the terminal.
- A failed call is returned as a tool error with the usual JSON object (`exitCode`, `reason`, `message`, `hint`).
- Calls may arrive in parallel. Writes run one at a time, so duplicate and limit checks see the previous write.
- The server also gives the client short instructions, with the same rules as the skill.

| Option | Meaning |
|---|---|
| `--read-only` | Expose only the reading tools, and block writes |
| `--timeout SECONDS` | Stop a call after this long (default 120) |
| `--list-tools` | Print the tools as JSON and exit |
| `--http`, `--host`, `--port` | Serve over HTTP: see [mcp-remote.md](mcp-remote.md) |

## Safety

- **Writes need two things.** A tool that changes data does nothing until it is called with `yes=true`; `dry_run=true` returns the exact request without sending it. The model sets `yes` itself, so **keep your client asking you before it runs these tools**: that is where you, and not the model, approve.
- **`--read-only`** removes every writing tool and also sets `TPER_READ_ONLY=1` for the commands. Use it whenever you only need to ask questions: `tper mcp --read-only`.
- **Complaints are real.** `tper_claim_file` sends one to TPER in your name, and refuses duplicates. Read the text in the preview before you approve it. Personal data is masked in previews.
- **No local files.** No tool parameter takes a path, so a model without a shell cannot use this server to read or write your files.
- **Options cannot be smuggled in.** Values are passed as `--flag=value` or after `--`, without a shell.
- **Secrets stay out of the conversation.** Signing in is not a tool, and no tool returns tokens or cookies.
- **What the model reads goes to its provider.** Tool results become part of the conversation, as with any MCP server.

## Troubleshooting

| Problem | What to do |
|---|---|
| The client says the server failed to start, or "command not found" | Use the full path of `tper` (see [Install](#install)). Run `tper mcp --list-tools` in a terminal to see the error. |
| `missingDependency` | The `mcp` extra is missing: run the install command above again with `--force`. |
| It works in the terminal, but not in the client | Clients pass only a few environment variables to servers. Set yours (`TPER_CACHE_DIR`, proxies, `REQUESTS_CA_BUNDLE`) in the `env` block of the server entry, or put them in the config file. |
| `exitCode: 2` | Something local is missing: the open data could not be downloaded, or there is no complaint profile (`tper claim profile init`). The message says which. |
| Calls time out | Raise `--timeout`, and the client's own limit (`tool_timeout_sec` in Codex). |
| `tper mcp` in a terminal seems to hang | It is waiting for a client. Press Ctrl-C. |
