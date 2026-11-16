# Installing the Cost Seg Smart MCP server (for AI agents such as Cline)

This is a **hosted, remote** MCP server. There is nothing to clone, build or run locally,
and no API key.

- Endpoint: `https://costsegsmart.com/mcp`
- Transport: Streamable HTTP
- Auth: none

## Cline

Add this entry to `cline_mcp_settings.json` (Cline > MCP Servers > Configure):

```json
{
  "mcpServers": {
    "cost-seg-smart": {
      "type": "streamableHttp",
      "url": "https://costsegsmart.com/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Save the file. Cline connects and lists two tools: `get_cost_seg_quote` and
`get_cost_seg_payment_link`.

## Verify

Ask: "What would a cost segregation study cost for a $750,000 short-term rental, at a 32% bracket?"
The agent should call `get_cost_seg_quote` and return a study cost plus Year-1 estimates.

## Notes

- `get_cost_seg_quote` is read-only and safe to call repeatedly.
- `get_cost_seg_payment_link` only creates a Stripe Checkout URL. Nothing is charged until a
  person opens it and pays in their browser.
