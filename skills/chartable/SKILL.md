---
name: chartable
description: >-
  Zero-auth Streamable HTTP MCP server for Chartable (chartable-mcp v2.1.0, 5 live tools): generate Economist, Financial Times, NYT, Bloomberg, Swiss, and Linear editorial SVG charts and multi-period animated Bar Chart Races (/c/<id>), browse cited public-record datasets, query live Apple Podcasts Top 100 charts, and mint permanent Podcast SmartLinks (/s/<slug>).
license: MIT
compatibility: Streamable HTTP MCP client (https://chartable.org/api/mcp)
metadata:
  author: FlicLabs / Chartable
  version: "1.0.0"
  homepage: https://chartable.org/mcp
  repository: https://github.com/FlicLabs/chartable-mcp
---

# Chartable MCP Server (`chartable-mcp` v2.1.0)

Use this skill whenever the user needs capabilities provided by **Chartable** via its live Streamable HTTP Model Context Protocol (MCP) server.

## 1. Connect the Remote MCP Server

- **Streamable HTTP Endpoint:** `https://chartable.org/api/mcp`
- **Website / Docs:** https://chartable.org/mcp
- **Official MCP Registry ID:** `io.github.FlicLabs/chartable`

Authentication: **Zero-auth** (no API key or account required).

```bash
claude mcp add --transport http chartable https://chartable.org/api/mcp
```

## 2. Live MCP Tools (5 Verified Tools)

| Tool | Parameters (`*` required) | Description |
| --- | --- | --- |
| `create_chart` | `title`*, `subtitle`, `chartType`, `theme`, `seriesNames`*, `rows`*, +3 more | Create a publication-grade Economist/FT/NYT/Bloomberg/Swiss/Linear chart or multi-period Bar Chart Race (bar-race) on chartable.org and return a live interactive URL, direct SVG… |
| `list_public_datasets` | `category` | List Chartable verified cited public-record datasets (World Bank GDP & Population Bar Chart Races, BLS CPI, Federal Reserve, Freddie Mac, S&P 500, Cloud Market Share, IAB Podcast… |
| `get_podcast_charts` | `country`, `genre`, `limit` | Fetch live real-time Apple Podcasts Top Charts by country and category/genre (all, 1321 Business, 1318 Tech, 1489 News, 1303 Comedy, 1488 True Crime, 1512 Health, 1324 Society &… |
| `search_podcasts` | `query`*, `country` | Search Apple Podcasts directory by show name or host and check whether the show is currently charting in Top 100. |
| `create_podcast_smartlink` | `title`*, `slug`, `author`, `artworkUrl`, `appleUrl`, `spotifyUrl`, +2 more | Create a permanent free Chartable.org Podcast SmartLink (/s/<slug>) routing listeners to Apple Podcasts, Spotify, YouTube, and RSS with click tracking. |

## 3. Recommended Workflows

1. Create an Economist-style SVG chart and shareable permalink from my quarterly metrics table.
2. List Chartable's verified public datasets and generate a multi-period Bar Chart Race.
3. Fetch live Apple Podcasts Top Tech charts and mint a permanent Podcast SmartLink.

## 4. Guardrails

- Call the live MCP tools directly rather than guessing or fabricating responses.
- Verify required parameters against the live tool schema before invoking state-changing tools.
- For full endpoint details and privacy/security terms, consult https://chartable.org/mcp and https://chartable.org/privacy.
