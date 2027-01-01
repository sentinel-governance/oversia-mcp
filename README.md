<p align="center"><img src="assets/oversia-logo-128.png" width="96" alt="Oversia logo"></p>

<h1 align="center">Oversia: AI agent approval</h1>
<p align="center"><b>Your AI can spend and sign for you. Oversia makes it ask you first.</b><br>
Human-in-the-loop approval for Claude, ChatGPT, Cursor, VS Code and any MCP client.</p>

<p align="center">
<a href="https://oversia.ai">oversia.ai</a> ·
<a href="https://claude.ai/directory/connectors/oversia">Claude directory</a> ·
<a href="https://chatgpt.com/plugins/plugin_asdk_app_6b26ea59c12c8191bfdf681d1ef00618">ChatGPT plugin</a> ·
<a href="https://registry.modelcontextprotocol.io/v0/servers?search=ai.oversia">MCP Registry</a> ·
<a href="https://oversia.ai/help/connect">Setup guide</a>
</p>

<p align="center"><a href="https://mcptry.com/servers/ai.oversia/oversia"><img src="https://mcptry.com/badge/ai.oversia/oversia" alt="mcptry status"></a> <a href="https://mcptry.com/servers/ai.oversia/ai-act-check"><img src="https://mcptry.com/badge/ai.oversia/ai-act-check" alt="mcptry status: AI Act checker"></a> <a href="https://github.com/sentinel-governance/oversia-mcp/stargazers"><img src="https://img.shields.io/github/stars/sentinel-governance/oversia-mcp?style=flat&label=stars&color=2e3bff" alt="GitHub stars"></a> <a href="https://github.com/sentinel-governance/oversia-mcp/discussions"><img src="https://img.shields.io/badge/questions-ask%20here-12c98a" alt="Ask a question"></a></p>

<p align="center"><img src="assets/ask-first-demo.gif" width="760" alt="Example, 20 seconds: you ask Claude to book a Lisbon hotel and to ask you first. It costs 240 euros, over a 50 euro limit, so Oversia asks you on your phone. You tap Yes, go ahead. Claude goes ahead and you keep the receipt."></p>

<p align="center">▶ <b><a href="https://www.youtube.com/watch?v=-vIpcDzFBEw">Watch how it works</a></b> (56 seconds)</p>

<p align="center">⭐ <b>Find it useful? <a href="https://github.com/sentinel-governance/oversia-mcp">Star this repo</a></b> so other people can find it.</p>

---

Oversia is a remote **MCP server** that adds a human approval step to AI agents. Your AI gets on with everyday things inside your limits, and only stops to ask you when something looks unusual or breaks your rules: a big spend, a shop you haven't listed, a loan, a contract or anything you've said must always ask. Then your phone asks: take a breath, then tap **Yes** or **Stop**.

| | |
|---|---|
| **MCP endpoint** | `https://oversia.ai/mcp` (OAuth 2.1, sign in and press Allow, no API key) |
| **Free AI Act checker** | `https://oversia.ai/mcp/free` (no account) |
| **Free AI Act chatbot notice** | [Paste one line](docs/ai-notice.md), 17 languages. Or [check your site first](https://oversia.ai/ai-notice) |
| **Transport** | Streamable HTTP |
| **Registry names** | `ai.oversia/oversia`, `ai.oversia/ai-act-check` |
| **Languages** | English, German, French, Italian, Spanish, Dutch, Portuguese (Brazil), Indonesian, Hindi, Japanese, Korean, Polish, Swedish, Turkish, Vietnamese, Thai, Arabic |
| **Android app** | [Also on Google Play](https://play.google.com/store/apps/details?id=ai.oversia.app) |

## What it does

- **Belt and braces for your AI:** better to have it and not need it than need it and not have it. Anything over your limits, outside your shops or against your rules waits for your OK
- **AI spending limits:** a per-buy limit plus a weekly or monthly budget
- **Always ask** for credit, renewals, travel and health
- **Stop all:** one button cuts off every AI you connected. You're back in charge (free, always)
- **A receipt for every decision**
- **Subscription check:** before a subscription renews, Oversia asks if you still use it. Keep it, or see how to cancel. Covers what your AI signs up for and what you add. No bank access
- **One link, one limit, one Stop all for every AI:** Claude, ChatGPT, Cursor, VS Code and any MCP client
- **Family mode, included in Personal:** kids can ask the family AI, only a parent can say yes (up to 5 children, game money and sign-ups always ask, Stranger alerts). Works with ChatGPT and more today; Claude is adults-only for now. See [oversia.ai/for-families](https://oversia.ai/for-families)
- **Family for parents, included in Personal:** a grown-up son or daughter and a parent agree limits together. Small buys stay with the parent, big or risky asks wait for the helper's yes too, and either can end it. It won't catch everything, and asks made through Claude are not shared. See [oversia.ai/for-families](https://oversia.ai/for-families#parents)

**For small businesses: Human in the loop. On the record.** Human-in-the-loop approvals for AI tools, with a sealed, dated record of every approval and stop to help show the human oversight the **EU AI Act** requires for high-risk AI, plus a free EU AI Act checker.

A connected AI app can ask, but never approve. Only a person can say yes, signed in to Oversia. The link in an email can stop an ask, never approve it.

**One firm, everyone's AI:** invite your people, and each connects their own AI. You choose how many must say yes, from one person to everyone, and it can change with the amount. One no stops it. See [oversia.ai/business](https://oversia.ai/business)

**Ask your group, free:** no AI needed. Send one link, everyone taps Yes or No, and the ring closes when enough people say Yes. Quick for friends (one tap, no sign-up, names not checked), or checked by email for family, clubs and work. See [oversia.ai/rings/start](https://oversia.ai/rings/start). Need more than a quick answer? **Make it binding** works in 19 countries.

**Security:** a security log of sign-ins and new passkeys, phones and keys, an email when one is added, and "sign out all other devices". In Personal, once you set up a passkey or phone key, every Yes needs it.

## Connect in 30 seconds

Connector link: **`https://oversia.ai/mcp`**

| App | Guide |
|---|---|
| Claude (web, desktop, mobile) | [docs/claude.md](docs/claude.md) |
| ChatGPT | [docs/chatgpt.md](docs/chatgpt.md) |
| Cursor | [docs/cursor.md](docs/cursor.md) |
| VS Code and GitHub Copilot | [docs/vs-code.md](docs/vs-code.md) |
| Gemini and Gemini CLI | [docs/gemini.md](docs/gemini.md) |
| Mistral Le Chat | [docs/le-chat.md](docs/le-chat.md) |
| Perplexity | [docs/perplexity.md](docs/perplexity.md) |
| Any other MCP client | Paste the connector link, sign in and press Allow |

Claude Code:

```bash
claude mcp add --transport http oversia https://oversia.ai/mcp
```

Or add the [Oversia plugin](plugin/README.md), which also brings the "ask first" and EU AI Act skills:

```
/plugin marketplace add sentinel-governance/oversia-mcp
/plugin install oversia@oversia
```

Generic `mcp.json`:

```json
{ "mcpServers": { "oversia": { "url": "https://oversia.ai/mcp" } } }
```

## Tools

| Tool | Account | What it does |
|---|---|---|
| `ask_before_acting` | Personal | Checks a purchase, payment, sign-up or loan with you before your AI does it. Returns go ahead, no, or wait. |
| `check_ask` | Personal | Waits up to a minute for your answer to a held ask. |
| `log_decision` | Business | Records an AI decision and holds it for a person when it is over one of your limits. |
| `get_decision` | Business | Shows the status and proof link of one recorded decision. |
| `list_held` | Business | Lists the decisions waiting for a person. |
| `check_ai_act` | Free, no account | Answers whether the EU AI Act applies to a business, and what to do next. |
| `explain_ai_act` | Free, no account | Explains one AI Act duty in plain English. |
| `ai_act_dates` | Free, no account | Lists the AI Act dates that matter. |
| `get_ai_notice` | Free, no account | Writes a short "you are talking to an AI" notice for a website or chatbot. |

The tools you see depend on your account. The free AI Act tools also work without an account at `https://oversia.ai/mcp/free`.

## Try it

- "Ask me first before you buy anything over €50."
- "Buy these trainers for €120." Your AI checks with Oversia, you get an alert, and nothing happens until you say yes.
- "What is my AI waiting for me to approve?"
- "Does the EU AI Act apply to my business?"

## Pricing

| Plan | Price |
|---|---|
| Personal | **Free forever for the first 10,000 users.** No card. Family included (up to 5 family members, from kids to grandparents). After 10,000: 3 free asks, then a paid plan. Stop all is free, always |
| Small business | **Free for a year for the first 100 firms.** No card. Then €19 a month or €190 a year if you choose it, or it stops. Up to 5 people and any number of AI tools. Each step of €5 a month (€50 a year) adds 1 person and 10,000 decisions a month. 250 staff or more: from €1,250 a month |

## Your data

Oversia stores a short summary of each action your AI asks about (what, who, how much, your answer). It never asks for passwords or card numbers, does not sell your data and does not use it to train AI. Oversia sees what your AI sends it; it can't stop things your AI does without asking. [Privacy policy](https://oversia.ai/privacy) · [Terms](https://oversia.ai/terms)

## Listed on

[Claude directory](https://claude.ai/directory/connectors/oversia) ·
[ChatGPT plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6b26ea59c12c8191bfdf681d1ef00618) ·
[Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=ai.oversia) ·
[Glama](https://glama.ai/mcp/connectors/ai.oversia/oversia) ·
[mcp.so](https://mcp.so/servers/oversia-ai-agent-approval-asks-you-before-your-ai-buys) ·
[mcptry](https://mcptry.com/servers/ai.oversia/oversia) ·
[Awesome AI Governance](https://github.com/agentrust-io/awesome-ai-governance)

## Support

Email [support@oversia.ai](mailto:support@oversia.ai) ask in [Discussions](https://github.com/sentinel-governance/oversia-mcp/discussions), or open an issue. Updates are posted under [Releases](https://github.com/sentinel-governance/oversia-mcp/releases): choose **Watch → Custom → Releases** to hear about them.

Follow Oversia on X: [@Oversiaai](https://x.com/Oversiaai)

---

This repository holds public documentation only. The Oversia service is closed source and built on patent-pending technology. Oversia™ is a trade mark of Sentinel Governance Ltd (UK application UK00004491788). The documentation text is licensed CC BY 4.0; the name and logo are not. Not legal advice.

<sub>Keywords: AI agent approval, human in the loop, ask before buying, AI spending limit, agent guardrails, AI agent safety, human oversight, EU AI Act, MCP server, Claude connector, ChatGPT app, remote MCP, OAuth MCP.</sub>
