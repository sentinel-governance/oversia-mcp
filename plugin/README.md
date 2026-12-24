# Oversia

**Your AI can spend and sign for you. Oversia makes it ask you first.**

Set your limits once. Claude gets on with everyday things inside them. A big spend, a loan, a contract or a new subscription waits until you say yes on your phone.

## What you can say

- "Ask me first before you buy anything over €50."
- "Book the hotel, but check with me before you pay."
- "What is waiting for my approval?"
- "Does the EU AI Act apply to my business?"

## Add it in Claude Code

```
/plugin marketplace add sentinel-governance/oversia-mcp
/plugin install oversia@oversia
```

Then sign in to Oversia and press Allow.

## Your first test

Say: "This is a test. Check with Oversia before you buy a €60 gift card."

Oversia asks you. Tap No. Claude stops, and nothing is bought. This uses one of your 3 free asks.

## What each part does

| Part | What it does | Where |
|---|---|---|
| Your limits | Set an amount once. Small things go ahead, bigger ones wait for you | Oversia |
| Yes or No | Before Claude pays, signs or borrows, you decide on your phone | Claude + Oversia |
| One link for every AI | The same limits cover every AI you connect | Oversia |
| Stop all | Cuts off every AI you connected. Free, always | Oversia |
| Still using it? | Asks before a subscription renews. Keep it, or see how to cancel | [Oversia](https://oversia.ai/me/subscriptions) |
| Rings | Ask friends or your team. When enough say yes, the ring closes. Free, no AI needed | [Oversia](https://oversia.ai/rings/start) |
| More than one yes | A business chooses how many must say yes, from one person to everyone | [Oversia Business](https://oversia.ai/business) |
| Monthly record | One page that shows a person stayed in charge of your AI | [See a sample](https://oversia.ai/sample) |
| Free AI notice | Tells your website visitors they are chatting with an AI | Claude, or [oversia.ai](https://oversia.ai/ai-notice) |

## What is inside

| Part | What it does |
|---|---|
| `ask-before-spending` skill | Checks with you before Claude buys, books, borrows, subscribes or signs |
| `eu-ai-act-check` skill | Plain-English EU AI Act answers, dates and a free chatbot notice |
| `oversia` connector | Your Oversia account. Sign in and press Allow |
| `oversia-ai-act` connector | The free AI Act tools. No account needed |

## Who it is for

- **You:** spending limits, a phone alert when something needs your yes, a receipt for every decision, and a Stop all button that cuts off every AI you connected. For adults, 18 and over.
- **Small businesses:** a person approves the refunds, price changes and other actions you choose, with a dated record of each one.

## What it sends

The plugin runs no code on your computer. It talks only to `https://oversia.ai`:

- **Approvals:** a short summary of the action (what, who gets paid, how much, what kind). Your answer is stored with it.
- **AI Act questions:** the answers or question you give, to work out the reply.

It never asks for card numbers or passwords. Your data is not sold or used to train AI. [Privacy policy](https://oversia.ai/privacy) and [terms](https://oversia.ai/terms).

## Good to know

Oversia sees only what your AI sends it, so it cannot stop an action that an AI takes without asking. AI Act answers are guidance, not legal advice.

Approvals need an Oversia account: free to start, with paid plans for regular use. The AI Act tools are free and need no account. Help: [oversia.ai/help/connect](https://oversia.ai/help/connect) or [support@oversia.ai](mailto:support@oversia.ai).

Made by Sentinel Governance Ltd, an independent company. Not made or endorsed by Anthropic.
