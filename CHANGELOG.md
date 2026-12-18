# Changelog

## 2.3.0 · 2026-12-18

Preview for free with create_chart. Once the user approves $0.50 USD, call export_chart_once for one watermark-free SVG. A Machine Payments Protocol (MPP) client pays Starter Studio by card through Stripe. No pass or subscription required.

## 2.2.0 · 2026-12-18

Preview charts and podcast SmartLinks. Get 10 watermark-free chart SVGs for $5. Free previews and podcast tools. Publishing requires approval.

All notable changes to `FlicLabs/chartable-mcp` are documented in this file.

## [1.0.0] - 2026-12-12

### Added
- Official MCP Registry `server.json` (`2025-12-11` schema) with `io.github.FlicLabs/chartable`, `<=100`-char description, PNG/SVG icons, and Streamable HTTP remote `https://chartable.org/api/mcp`.
- Multi-client plugin manifests for Claude Code (`.claude-plugin/`), Cursor (`.cursor-plugin/`), OpenAI Codex (`.codex-plugin/`), and Open Agent Plugins 1.0.0 (`plugin.json`, `mcp.json`, `.mcp.json`).
- `glama.json` ownership manifest, `skills/chartable/SKILL.md` documenting all 5 live verified tools, `assets/icon.png` + `assets/icon.svg`, and `SECURITY.md`.
- GitHub Actions CI (`validate.yml`) and Official MCP Registry OIDC publishing workflow (`publish-mcp-registry.yml`).
