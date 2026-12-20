# Connect Oversia to Gemini: ask before your AI buys

Add Oversia to Google Gemini as a custom app, so Gemini asks you first before it buys, books or signs you up.

Connector link: `https://oversia.ai/mcp`

1. Open the Gemini web app and go to Settings, then Apps (connected apps).
2. Choose to add a custom app (MCP server) and paste the Oversia connector link below.
3. Sign in to Oversia and press Allow.
4. In a chat, say: "Ask me first before you buy anything."

Google currently offers custom apps to personal accounts in some countries only. Gemini CLI works everywhere: add the link to your Gemini CLI settings as shown below.

```json
{
  "mcpServers": {
    "oversia": {
      "httpUrl": "https://oversia.ai/mcp"
    }
  }
}
```

Menu names in Gemini can change. If a step looks different, look for "connectors", "apps" or "MCP" in its settings.

[Back to README](../README.md) · Full guide: https://oversia.ai/help/connect/gemini
