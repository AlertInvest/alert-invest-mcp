# Alert Invest MCP

[![mcptry](https://mcptry.com/badge/io.github.AlertInvest/alert-invest-mcp)](https://mcptry.com/servers/io.github.AlertInvest/alert-invest-mcp)

Official integration for the [Alert Invest stock screener](https://app.alert-invest.com/mcp?via=github). Use it to compare reported fund activity, insider purchases and valuation signals. This repository contains the client configuration and OpenClaw skill. The hosted service is read-only.

## Connect

Add **https://app.alert-invest.com/api/mcp** as a Streamable HTTP server. No local server or key is needed for previews.

For OpenClaw, review the [skill](SKILL.md) and run these commands to install and check the connection.

```sh
openclaw skills install git:AlertInvest/alert-invest-mcp
openclaw mcp set alert-invest '{"url":"https://app.alert-invest.com/api/mcp","transport":"streamable-http","requestTimeoutMs":115000,"supportsParallelToolCalls":false}'
openclaw mcp probe alert-invest --json
```

Start a fresh session. If you prefer a manual setup, copy the [skill folder](skills/alert-invest) into your workspace's skills directory and merge this entry into the existing configuration.

```json
{
  "mcp": {
    "servers": {
      "alert-invest": {
        "url": "https://app.alert-invest.com/api/mcp",
        "transport": "streamable-http",
        "requestTimeoutMs": 115000,
        "supportsParallelToolCalls": false
      }
    }
  }
}
```

For other clients use their remote MCP settings. [OpenClaw configuration reference](https://docs.openclaw.ai/gateway/config-extensions).

## Research skills

The [Alert Invest research pack](https://github.com/AlertInvest/alert-invest-skills) includes a router and 19 workflows. Start with the [weekly watchlist](https://github.com/AlertInvest/alert-invest-skills/blob/main/skills/alert-invest-weekly-watchlist-screener/SKILL.md) to review the available rows, then check a candidate against its latest filings. Install the selected skills separately in a compatible client or use the checklists manually. The pack uses this same MCP endpoint and respects your existing access level.

## Try a question

> Which companies appear in both reported insider buying and quarterly increases by tracked funds? Show the original ranks and reporting periods.

| Tool | Example arguments |
| --- | --- |
| list_rankings | `{}` |
| get_top_stocks | `{"ranking":"insiders"}` |
| screen_stocks | `{"maxPE":25,"minROIC":10}` |
| cross_rankings | `{"rankings":["insiders","fund-moves"]}` |

Free shows ranks 11 and 12 when available. Lists of 2–10 show only the last rank. A sole result stays private. Free access allows up to 100 calls per month per public IP. Empty previews do not rule out overlap in the Top 10. Filings can lag trades. These are research signals, separate from portfolio decisions.

[Pro](https://app.alert-invest.com/mcp?via=github#plans) includes the full screener, Top 10 comparisons and 3,000 monthly calls per account. Create a 90-day key in [Settings](https://app.alert-invest.com/screener/settings#agent-access). Configure the Authorization header privately as Bearer followed by a space and your key. Never paste credentials into chat, issues or shared files. Revoke exposed keys in Settings.

[Limits and setup](https://app.alert-invest.com/mcp?via=github) · [Research background](https://alert-invest.com/ai-info/) · [Support](https://alert-invest.com/contact/)
