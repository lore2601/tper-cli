# Remote MCP server

`tper mcp --http` serves the public part of [MCP mode](mcp.md) over HTTP, so the CLI can run on a server and be used from clients that cannot start a local program: claude.ai, ChatGPT, a phone, another computer. It is built on [FastMCP](https://gofastmcp.com/).

If your client runs on your own computer, you do not need this: [the local mode](mcp.md) is simpler and safer.

- [Read this first](#read-this-first)
- [Try it on your computer](#try-it-on-your-computer)
- [Put it on a server](#put-it-on-a-server)
- [Whose credentials](#whose-credentials)
- [Authentication](#authentication)
- [Connect a client](#connect-a-client)
- [Reference](#reference)
- [Troubleshooting](#troubleshooting)

## Read this first

**The server never uses stored credentials.** It serves only timetables, fares and news, which are public. This is enforced in the code, and tested: logins saved on that machine, in files or in variables, are not passed to the commands, and every call starts from an empty directory.

Also:

- Without authentication the server only listens on your computer. It refuses to start on any other address, or with a public URL.
- No tool can change anything: they all only read.
- Use HTTPS. The server itself speaks plain HTTP and expects a reverse proxy, or your hosting platform, to add TLS.
- Complaints are **not available remotely**, because they are sent with the personal data stored on a computer. File them with [the local mode](mcp.md) or the command line.

## Try it on your computer

```bash
pipx install --force "tper-cli[remote]"
tper mcp --http
```

This serves `http://127.0.0.1:8000/mcp`, without authentication, to programs on this computer only. `http://127.0.0.1:8000/health` answers `{"status":"ok"}`.

## Put it on a server

You need a machine with Docker and a domain name that points to it. The repository has a `Dockerfile`; [Caddy](https://caddyserver.com/) gets the TLS certificate by itself.

**1. Settings.** Create `mcp.env`, readable only by you (`chmod 600 mcp.env`):

```bash
TPER_MCP_PUBLIC_URL=https://tper.example.com
# the output of: openssl rand -hex 32
TPER_MCP_TOKEN=...
```

**2. `compose.yaml`**, next to it:

```yaml
services:
  tper:
    build: https://github.com/lore2601/tper-cli.git
    command: ["--timeout", "120"]
    env_file: mcp.env
    volumes: ["data:/data"]
    restart: unless-stopped
    read_only: true
    tmpfs: ["/tmp"]
    cap_drop: ["ALL"]
    security_opt: ["no-new-privileges:true"]
  caddy:
    image: caddy:2
    command: caddy reverse-proxy --from tper.example.com --to tper:8000
    ports: ["80:80", "443:443"]
    volumes: ["caddy:/data"]
    restart: unless-stopped
volumes:
  data:
  caddy:
```

**3. Start it** and check that strangers are kept out:

```bash
docker compose up -d --build
curl https://tper.example.com/health                                    # {"status":"ok"}
curl -s -o /dev/null -w '%{http_code}\n' -X POST https://tper.example.com/mcp   # 401
```

**Without Docker:** install the `remote` extra as above, set the same variables, run `tper mcp --http` under systemd or similar, and point your reverse proxy at `127.0.0.1:8000`.

**On a hosting platform** (Cloud Run, Fly.io, Render...): deploy the `Dockerfile`, add the arguments `--port N` if the platform expects a port other than 8000, and store the variables as secrets. A persistent disk on `/data` is needed only with OAuth. Use a single instance. Health checks must send your public name, or `localhost`, as `Host`.

**Several of these CLIs on one machine:** give each its own name (`tper.example.com`, `other.example.com`).

## Whose credentials

None. The complaint tools are not offered, and a complaint profile saved on the server would not be used.

## Authentication

This decides who may use the server. Choose one, or set both: then either is accepted, and whoever has the token is not checked against the list.

### A token

`TPER_MCP_TOKEN` is a secret of at least 32 characters (`openssl rand -hex 32`) that clients send as `Authorization: Bearer ...`. It is the simplest choice for Claude Code, Codex, Antigravity, Gemini CLI, Cursor and VS Code. To revoke it, change it and run `docker compose up -d`.

### Sign in with Google or GitHub

claude.ai and ChatGPT expect an OAuth login. The server offers one and lets in **only the accounts you list**; anyone else can sign in with Google or GitHub, but every call is refused.

| Variable | Value |
|---|---|
| `TPER_MCP_OAUTH` | `google` or `github` |
| `TPER_MCP_OAUTH_CLIENT_ID`, `TPER_MCP_OAUTH_CLIENT_SECRET` | from the OAuth application you create, see below |
| `TPER_MCP_ALLOWED_USERS` | who may use the server, separated by commas. Google: e-mail addresses. GitHub: user names or, better, numeric ids (`https://api.github.com/users/NAME`), which cannot pass to someone else if an account is renamed |
| `TPER_MCP_PUBLIC_URL` | the public address, `https://`, without a path |

- **GitHub:** *Settings → Developer settings → OAuth Apps → New OAuth App*. Authorization callback URL: `https://tper.example.com/auth/callback`.
- **Google:** [Google Cloud console](https://console.cloud.google.com/auth/clients) → *Create client* → *Web application*. Authorized redirect URI: `https://tper.example.com/auth/callback`.

The first time, the server shows a page that names the application asking for access. Approve it only if you have just started the connection yourself. The state of these logins is stored, encrypted, in `/data/fastmcp`. Changes to the list take effect when the container is created again (`docker compose up -d`).

## Connect a client

The address is always `https://tper.example.com/mcp`.

### Claude Code

```bash
claude mcp add --scope user --transport http tper https://tper.example.com/mcp \
  --header "Authorization: Bearer $TPER_MCP_TOKEN"
```

With OAuth, leave out the `Authorization` header, then run `/mcp` in a session and choose to authenticate.

### claude.ai, Claude Desktop and mobile

Add a custom connector in the *Connectors* settings and paste the address; the sign-in page opens when you connect. Use OAuth: the form may also offer request headers for a token, but not everywhere. The connection starts from Anthropic's servers, so the address must be reachable from the internet. Reference: [authentication for connectors](https://claude.com/docs/connectors/building/authentication).

### ChatGPT

Turn on developer mode in the settings, create a connector with the address above and choose OAuth. ChatGPT does not accept a fixed token. The menus change often and depend on the plan.

### OpenAI Codex

In `~/.codex/config.toml`:

```toml
[mcp_servers.tper]
url = "https://tper.example.com/mcp"
bearer_token_env_var = "TPER_MCP_TOKEN"
```

The values are names of variables, which Codex reads each time it starts: set them in your shell profile. With OAuth, leave out `bearer_token_env_var` and run `codex mcp login tper`.

### Google Antigravity

In `~/.gemini/config/mcp_config.json` (see [mcp.md](mcp.md#google-antigravity) about the location):

```json
{
  "mcpServers": {
    "tper": {
      "serverUrl": "https://tper.example.com/mcp",
      "headers": {
        "Authorization": "Bearer SERVER_TOKEN"
      }
    }
  }
}
```

### Gemini CLI, Cursor, VS Code and others

The same headers, with these differences:

- **Gemini CLI** (`~/.gemini/settings.json`): `httpUrl` instead of `serverUrl`.
- **Cursor** (`~/.cursor/mcp.json`): `url`.
- **VS Code** (`.vscode/mcp.json`): `url`, with `"type": "http"`, inside `servers` instead of `mcpServers`.
- **Anything else:** transport "streamable HTTP".

These files then contain secrets: do not commit them.

## Reference

| Option | Meaning |
|---|---|
| `--http` | Serve over HTTP |
| `--host ADDRESS` | Address to listen on (default `127.0.0.1`; `0.0.0.0` in the container) |
| `--port N` | Port (default 8000) |
| `--timeout SECONDS` | Stop a call after this long (default 120) |

Secrets are read only from environment variables, because other users of a machine can see command lines. The commands that the server runs receive neither the `TPER_MCP_*` variables nor any credential of the server: only `TPER_BASIN`, `TPER_FARE_PROFILE`, `TPER_READ_ONLY` and the policy in `config.toml`.

```
client ──HTTPS──▶ reverse proxy ──HTTP──▶ tper mcp --http ──child process──▶ tper --format json <command>
                                          (authentication)
```

- [`mcp_tools.py`](../src/tper_cli/mcp_tools.py) (`REMOTE`) says what may pass to the commands: anything not listed is dropped.
- [`mcp_http.py`](../src/tper_cli/mcp_http.py) adds FastMCP's HTTP transport and authentication; the way tools run is that of [the local mode](mcp.md#how-it-works).
- Sessions are stateless: clients do not need to reconnect after a restart.
- With a public URL set, requests for other host names, or from other web origins, are refused.
- At most eight commands run at the same time.

## Troubleshooting

| Problem | What to do |
|---|---|
| `unsafeOrInvalidSetup` at start | The message says which variable is missing or wrong. |
| `missingDependency` | Install the `remote` extra, not only `mcp`. |
| `401` | The token is wrong, or the account that signed in is not in `TPER_MCP_ALLOWED_USERS`. |
| `421 Misdirected Request` | The `Host` header is not the one of `TPER_MCP_PUBLIC_URL`. Fix the variable, or make the proxy pass the original host. |
| `redirect_uri` error from Google or GitHub | The callback in their settings must be exactly your public URL followed by `/auth/callback`. |
| Long calls are cut off | Raise the read timeout of the proxy, and `--timeout`. |
