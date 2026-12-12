# Dis plugin for coding agents

[Dis](https://disein.app/) is a design tool for you and your coding agents. It's an unlimited design canvas on your Mac that Claude Code, Codex, Cursor and other MCP agents edit live, on the same canvas you work on: auto layout, components, tokens, motion, versions and comments. Free for macOS.

This repo contains no app source code. It packages two things so agents can use Dis:

- **MCP server config.** Dis runs a local MCP server at `http://127.0.0.1:7979/mcp` (streamable HTTP) while the app is open.
- **`dis-design` skill.** It covers design workflow and judgment for Dis: brief → direction → plan → system → build → critique, with Dis `lint` and screenshots, numeric rules for spacing, type, color, contrast and accessibility, checks against the "AI look", and validated op recipes. Dis also installs this skill itself when you connect an agent. The copy here is for agent directories and manual installs.

## 1. Install Dis first

Download it from **https://disein.app/download** (macOS, Apple silicon and Intel), or use Homebrew:

```sh
brew tap aksolab/tap
brew trust aksolab/tap   # Homebrew 6+ asks you to trust third-party taps
brew install --cask aksolab/tap/dis
```

Open Dis once. It starts the MCP server and writes a per-install access token to `~/.dis/mcp.json`. Agents must send that token as `Authorization: Bearer <token>`.

**Easiest way to connect:** in Dis, go to **Settings → Agents → Connect**. This writes the server, the token and the skill for Claude Code, Codex, Cursor, Claude Desktop and Pi. The per-agent options below are alternatives.

## 2. Connect your agent

### Claude Code (plugin: MCP + skill)

```
/plugin marketplace add AksoLab/dis-plugin
/plugin install dis@aksolab
```

The plugin reads the token from `~/.dis/mcp.json` on each connect through a `headersHelper` script (`scripts/dis-auth-header`), so you don't paste anything.

### Cursor

[**Add to Cursor**](cursor://anysphere.cursor-deeplink/mcp/install?name=dis&config=eyJ1cmwiOiJodHRwOi8vMTI3LjAuMC4xOjc5NzkvbWNwIn0%3D)

```
cursor://anysphere.cursor-deeplink/mcp/install?name=dis&config=eyJ1cmwiOiJodHRwOi8vMTI3LjAuMC4xOjc5NzkvbWNwIn0%3D
```

The link adds `dis` to `~/.cursor/mcp.json`. Cursor can't read the token from a file, so either:

- open or restart Dis: it adds the token to any `dis` entry that points at Dis, or
- use `mcp/cursor.json` with `export DIS_MCP_TOKEN=…`.

### Codex

Use Dis **Settings → Agents → Connect Codex**, or add `mcp/codex.toml` to `~/.codex/config.toml`:

```sh
codex mcp add dis --url http://127.0.0.1:7979/mcp --bearer-token-env-var DIS_MCP_TOKEN
```

### Skill only (any agent, via [skills.sh](https://skills.sh))

```sh
npx skills add AksoLab/dis-plugin
```

### Any other MCP client

Use `mcp/generic.json`: an HTTP server at `http://127.0.0.1:7979/mcp` with the header `Authorization: Bearer <token>`. Print the header with:

```sh
scripts/dis-auth-header
```

## Troubleshooting

- **Connection refused / server not found.** Dis isn't running. Open Dis; the server only runs while the app is open. It listens on port **7979**. If that port is busy, it uses the next free port up to 7989 and records the URL in `~/.dis/mcp.json` (`"url"`). Run `lsof -iTCP:7979 -sTCP:LISTEN` to see what holds the port.
- **401 "missing or wrong bearer token".** The token is missing or stale (for example after reinstalling Dis). Reconnect the agent in Dis **Settings → Agents**, or restart Dis so it updates `dis` entries in agent configs.
- **403 "forbidden host".** Use `127.0.0.1` or `localhost` with the exact port. Browsers can't call the server.
- **Tools show up but nothing changes.** Open or create a document in Dis. Agents work on the document that is open.

## Repo layout

```
.claude-plugin/   Claude Code plugin + marketplace manifests
.cursor-plugin/   Cursor plugin + marketplace manifests
.mcp.json         Claude Code MCP config (headersHelper → scripts/dis-auth-header)
mcp/              Configs for Cursor, Codex and generic MCP clients
skills/dis-design Agent skill (synced from the Dis app repo)
scripts/          dis-auth-header (prints the auth header), sync-skill (maintainers)
```

Maintainers: `scripts/sync-skill <path-to-dis-repo>` re-copies `skills/dis-design` from the app repo, which is the source of truth.

## License

[MIT](LICENSE). The license covers the files in this repository only (plugin manifests, configs, scripts and the `dis-design` skill). It does not cover the Dis app or the Dis name and logo (`assets/icon.png`); the app has its own [terms](https://disein.app/terms). [Privacy policy](https://disein.app/privacy).
