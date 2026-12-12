# Chartable — AI Editorial Charts, Bar Races & Podcast SmartLinks MCP

[![FlicLabs/chartable-mcp MCP server](https://glama.ai/mcp/servers/FlicLabs/chartable-mcp/badges/score.svg)](https://glama.ai/mcp/servers/FlicLabs/chartable-mcp) [![skills.sh](https://img.shields.io/badge/skills.sh-chartable--mcp-111827)](https://skills.sh/fliclabs/chartable-mcp) [![MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.FlicLabs%2Fchartable-2563eb)](https://registry.modelcontextprotocol.io/v0/servers?search=chartable) [![Validate Manifests & Skills](https://github.com/FlicLabs/chartable-mcp/actions/workflows/validate.yml/badge.svg)](https://github.com/FlicLabs/chartable-mcp/actions/workflows/validate.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

Zero-auth Streamable HTTP MCP server for Chartable (chartable-mcp v2.1.0, 5 live tools): generate Economist, Financial Times, NYT, Bloomberg, Swiss, and Linear editorial SVG charts and multi-period animated Bar Chart Races (/c/<id>), browse cited public-record datasets, query live Apple Podcasts Top 100 charts, and mint permanent Podcast SmartLinks (/s/<slug>).

- **Remote MCP Endpoint:** `https://chartable.org/api/mcp`
- **Live Server Info:** `chartable-mcp` `v2.1.0` (5 verified live tools)
- **Official MCP Registry:** `io.github.FlicLabs/chartable`
- **Website & Documentation:** [https://chartable.org/mcp](https://chartable.org/mcp)
- **Privacy & Security:** [https://chartable.org/privacy](https://chartable.org/privacy) · [SECURITY.md](./SECURITY.md)

---

## Install as a Plugin or Agent Skill

### Claude Code Plugin Marketplace (MCP Server + Skill)
```text
/plugin install chartable --marketplace FlicLabs/chartable-mcp
```
Or add the marketplace first:
```text
/plugin marketplace add FlicLabs/chartable-mcp
/plugin install chartable@chartable
```

### Universal Agent Skills CLI (`npx skills`)
Works across Claude Code, Codex, Cursor, Windsurf, OpenClaw, OpenCode, Antigravity, and other Agent Skills clients:
```bash
npx skills add FlicLabs/chartable-mcp
```

### Validated Multi-Client Manifests Included
- **Official MCP Registry & Glama:** `server.json` (`io.github.FlicLabs/chartable`) + `glama.json`
- **Claude Code:** `.claude-plugin/marketplace.json` + `.claude-plugin/plugin.json` + `.mcp.json`
- **OpenAI Codex:** `.codex-plugin/plugin.json` + `.mcp.json`
- **Cursor:** `.cursor-plugin/marketplace.json` + `.cursor-plugin/plugin.json` + `mcp.json`
- **Open Agent Plugins 1.0.0:** `plugin.json` + `mcp.json` + `skills/chartable/SKILL.md`

---

## Connect the Remote MCP Server (All Clients)

> **Zero-Auth:** No API key or account signup is required to connect and call tools.

### Claude Code
```bash
claude mcp add --transport http chartable https://chartable.org/api/mcp
```

### Claude Desktop
1. Open **Settings → Connectors → Add custom connector** and enter `https://chartable.org/api/mcp`.
2. Or add via `mcp-remote` in `claude_desktop_config.json`:
```json
{
  "mcpServers": {
    "chartable": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://chartable.org/api/mcp"]
    }
  }
}
```

### OpenAI Codex
```bash
codex mcp add chartable --url https://chartable.org/api/mcp
```
Or add to `~/.codex/config.toml`:
```toml
[mcp_servers.chartable]
url = "https://chartable.org/api/mcp"
```

### Cursor
[![Install in Cursor](https://img.shields.io/badge/Cursor-Install%20Chartable%20MCP-111827)](https://cursor.com/en/install-mcp?name=chartable&config=eyJ1cmwiOiAiaHR0cHM6Ly9jaGFydGFibGUub3JnL2FwaS9tY3AifQ%3D%3D)

Or add to `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global):
```json
{
  "mcpServers": {
    "chartable": {
      "url": "https://chartable.org/api/mcp"
    }
  }
}
```

### Windsurf
Add to `~/.codeium/windsurf/mcp_config.json`:
```json
{
  "mcpServers": {
    "chartable": {
      "serverUrl": "https://chartable.org/api/mcp"
    }
  }
}
```

### Cline
Add to `cline_mcp_settings.json`:
```json
{
  "mcpServers": {
    "chartable": {
      "type": "streamableHttp",
      "url": "https://chartable.org/api/mcp",
      "disabled": false
    }
  }
}
```

### Roo Code
Add to `.roo/mcp.json` or `mcp_settings.json`:
```json
{
  "mcpServers": {
    "chartable": {
      "type": "streamable-http",
      "url": "https://chartable.org/api/mcp"
    }
  }
}
```

### OpenCode
Add to `opencode.json`:
```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "chartable": {
      "type": "remote",
      "url": "https://chartable.org/api/mcp",
      "enabled": true
    }
  }
}
```

### OpenClaw
Add to `~/.openclaw/openclaw.json`:
```json
{
  "mcp": {
    "servers": {
      "chartable": {
        "url": "https://chartable.org/api/mcp",
        "transport": "streamable-http"
      }
    }
  }
}
```

### VS Code (GitHub Copilot)
[![Install in VS Code](https://img.shields.io/badge/VS%20Code-Install%20Chartable%20MCP-007ACC)](https://vscode.dev/redirect/mcp/install?name=chartable&config=%7B%22name%22%3A%20%22chartable%22%2C%20%22type%22%3A%20%22http%22%2C%20%22url%22%3A%20%22https%3A//chartable.org/api/mcp%22%7D)

Or add to `.vscode/mcp.json`:
```json
{
  "servers": {
    "chartable": {
      "type": "http",
      "url": "https://chartable.org/api/mcp"
    }
  }
}
```

### Zed
Add to Zed `settings.json`:
```json
{
  "context_servers": {
    "chartable": {
      "url": "https://chartable.org/api/mcp"
    }
  }
}
```

### Antigravity
Add to `~/.gemini/config/mcp_config.json`:
```json
{
  "mcpServers": {
    "chartable": {
      "url": "https://chartable.org/api/mcp"
    }
  }
}
```


---

## Verified Live MCP Tools (5 Tools)

Documented directly from live `POST https://chartable.org/api/mcp` JSON-RPC `tools/list` (`chartable-mcp` v2.1.0):

| Tool | Parameters (`*` required) | Description |
| --- | --- | --- |
| `create_chart` | `title`*, `subtitle`, `chartType`, `theme`, `seriesNames`*, `rows`*, +3 more | Create a publication-grade Economist/FT/NYT/Bloomberg/Swiss/Linear chart or multi-period Bar Chart Race (bar-race) on chartable.org and return a live interactive URL, direct SVG embed URL… |
| `list_public_datasets` | `category` | List Chartable verified cited public-record datasets (World Bank GDP & Population Bar Chart Races, BLS CPI, Federal Reserve, Freddie Mac, S&P 500, Cloud Market Share, IAB Podcast Revenue)… |
| `get_podcast_charts` | `country`, `genre`, `limit` | Fetch live real-time Apple Podcasts Top Charts by country and category/genre (all, 1321 Business, 1318 Tech, 1489 News, 1303 Comedy, 1488 True Crime, 1512 Health, 1324 Society & Culture… |
| `search_podcasts` | `query`*, `country` | Search Apple Podcasts directory by show name or host and check whether the show is currently charting in Top 100. |
| `create_podcast_smartlink` | `title`*, `slug`, `author`, `artworkUrl`, `appleUrl`, `spotifyUrl`, +2 more | Create a permanent free Chartable.org Podcast SmartLink (/s/<slug>) routing listeners to Apple Podcasts, Spotify, YouTube, and RSS with click tracking. |

---

## Machine Discovery Endpoints

| Standard | Live URL |
| --- | --- |
| Streamable HTTP MCP Endpoint | [`https://chartable.org/api/mcp`](https://chartable.org/api/mcp) |
| MCP Discovery Manifest | [`https://chartable.org/.well-known/mcp.json`](https://chartable.org/.well-known/mcp.json) |
| Hosted MCP Registry Manifest | [`https://chartable.org/server.json`](https://chartable.org/server.json) |
| LLM Documentation | [`https://chartable.org/llms.txt`](https://chartable.org/llms.txt) |

---

## Security, Privacy & License

- **Security:** See [SECURITY.md](./SECURITY.md) for responsible disclosure and architecture details.
- **Privacy:** [https://chartable.org/privacy](https://chartable.org/privacy)
- **Changelog:** See [CHANGELOG.md](./CHANGELOG.md)
- **License:** [MIT](./LICENSE)
