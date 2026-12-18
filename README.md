# Chartable MCP

Preview charts and SmartLinks free. Pay $0.50 per chart SVG via MPP or $5 for a 10-export pass.

[Try a free example](https://chartable.org/mcp) · [Server card](https://chartable.org/.well-known/mcp/server-card.json) · [Registry manifest](https://chartable.org/.well-known/server.json)

## Connect over Streamable HTTP

```json
{
  "mcpServers": {
    "chartable": {
      "type": "http",
      "url": "https://chartable.org/api/mcp"
    }
  }
}
```

Connect at https://chartable.org/api/mcp. Free chart previews carry a watermark. Get user approval before setting `publish: true`. Publishing is free and makes the chart and its data or the SmartLink public. SmartLinks track clicks. Apple processes podcast searches. Omit private details.

## Private SVG export · $0.50 USD

Preview for free with create_chart. Once the user approves $0.50 USD, call export_chart_once for one watermark-free SVG. A Machine Payments Protocol (MPP) client pays Starter Studio by card through Stripe. No pass or subscription required.

Send the chart fields, approvedCents set to 50, and a new random requestId. Keep payment credentials in the MPP client, out of prompts and tool arguments.

Chartable keeps payment and retry records. It doesn’t save or publish your chart.

If delivery fails, retry the identical request within 24 hours of the first payment attempt only if your MPP client can reuse the original payment credential. Check your payment history before paying again. If you were charged and either can’t retry or still have no export, email founders@persist.org with the request ID. Never email credentials.

## Use an export pass

A $5 pass covers 10 exports across the website and MCP. No subscription. Open https://chartable.org/api/mcp/access in the browser where your pass is active, or buy one there through Stripe. Select “Create key.” Save `Authorization: Bearer <key>` in your client’s secret settings. Keep the key out of chat, tool inputs and URLs. Replacing it revokes the old key.

With user approval, set `useCredit: true` and a new `requestId` to spend one credit on a watermark-free SVG without publishing. Retry the identical chart with the same ID to avoid spending twice. Chartable saves billing records and hashed references for retries, without storing drafts.

Neither `get_pricing` nor `prepare_checkout` charges you. Vercel and Cloudflare process requests. RSIO records the tool used, timing, errors and broad client category. Your client and hosting providers may keep logs.

## Tools

| Tool | Effect |
| --- | --- |
| `create_chart` | Return a free watermarked SVG without saving the chart. With user approval, publish a free chart and its data, or spend one export credit on a watermark-free SVG without publishing. |
| `list_public_datasets` | Browse free sample datasets with source names and links to the web studio. |
| `get_podcast_charts` | Request public Apple Podcasts charts for a supported country and genre. |
| `search_podcasts` | Search Apple Podcasts by show or host. Apple receives the query. Omit private details. |
| `create_podcast_smartlink` | Preview podcast destinations for free. Only publish with permission. Public SmartLinks track clicks. |
| `get_pricing` | Read pass terms. A valid bearer key also shows the current balance. No charge. |
| `prepare_checkout` | Return a Chartable link to review the one-time pass, buy through Stripe or link a pass. No charge or subscription. |

## Run a free example

```sh
curl -sS https://chartable.org/api/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"list_public_datasets","arguments":{}}}'
```

[Website](https://chartable.org) · [Privacy](https://chartable.org/privacy) · [License](LICENSE)
| `export_chart_once` | Preview for free with create_chart. Once the user approves $0.50 USD, call export_chart_once for one watermark-free SVG. A Machine Payments Protocol (MPP) client pays Starter Studio by card through Stripe. No pass or subscription required. |
