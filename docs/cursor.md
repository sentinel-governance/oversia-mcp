# Connect Oversia to Cursor: human approval for AI agents

Add Oversia to Cursor as a remote MCP server, so your agent asks a person before it spends money or takes a risky step.

Connector link: `https://oversia.ai/mcp`

1. Open Cursor Settings, then MCP (Tools & Integrations), and add a new MCP server.
2. Paste the configuration below into mcp.json and save.
3. Cursor opens a browser: sign in to Oversia and press Allow.

```json
{
  "mcpServers": {
    "oversia": {
      "url": "https://oversia.ai/mcp"
    }
  }
}
```

Menu names in Cursor can change. If a step looks different, look for "connectors", "apps" or "MCP" in its settings.

[Back to README](../README.md) · Full guide: https://oversia.ai/help/connect/cursor
