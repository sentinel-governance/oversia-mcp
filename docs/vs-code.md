# Connect Oversia to VS Code and GitHub Copilot: human approval for AI agents

Add Oversia to VS Code so GitHub Copilot's agent asks a person before it spends money or takes a risky step.

Connector link: `https://oversia.ai/mcp`

1. In VS Code, run the command "MCP: Add Server", choose HTTP, and paste the Oversia connector link below. Or add the configuration below to .vscode/mcp.json.
2. VS Code opens a browser: sign in to Oversia and press Allow.
3. In Copilot Chat agent mode, switch on the Oversia tools.

```json
{
  "servers": {
    "oversia": {
      "type": "http",
      "url": "https://oversia.ai/mcp"
    }
  }
}
```

Menu names in VS Code and GitHub Copilot can change. If a step looks different, look for "connectors", "apps" or "MCP" in its settings.

[Back to README](../README.md) · Full guide: https://oversia.ai/help/connect/vs-code
