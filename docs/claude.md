# Connect Oversia to Claude

Works on claude.ai, Claude Desktop and the Claude mobile apps.

**Fastest:** open the [Oversia listing in Claude's connector directory](https://claude.ai/directory/connectors/oversia) and press **Connect**.

**Or add it by link:**
1. In Claude, go to **Settings → Connectors → Add custom connector**.
2. Name it **Oversia** and paste `https://oversia.ai/mcp`.
3. Sign in to Oversia and press **Allow**.
4. In a chat, say: "Ask me first before you buy anything."

**Claude Code:**
```bash
claude mcp add --transport http oversia https://oversia.ai/mcp
```

[Back to README](../README.md) · Full guide: https://oversia.ai/help/connect
