# Free AI chatbot notice

Does your website have an AI chatbot? Since 2 August 2026, the EU AI Act says people must be told when they are chatting with an AI. This free notice tells them, in one line of code. It helps you meet the AI Act's chatbot rule.

## Add it

Paste this just before `</body>`:

```html
<script src="https://oversia.ai/notice.js" async></script>
```

No account, no card, no cookies. The notice follows your page's language (17 languages). When a visitor closes it, a small AI badge stays.

## Options

| Attribute | What it does |
|---|---|
| `data-lang="de"` | Forces one language |
| `data-position="bottom-right"` | Moves it to the right (bottom left by default) |
| `data-bottom="90"` | Lifts it by this many pixels, to sit above a chat button |
| `data-target="#chat"` | Puts it inside your own element |
| `data-review="yes"` | Adds "A person can review any decision". Only use it if that is true |

Example:

```html
<script src="https://oversia.ai/notice.js" data-position="bottom-right" data-bottom="90" async></script>
```

## Guides

[WordPress](https://oversia.ai/ai-notice/wordpress) ·
[Shopify](https://oversia.ai/ai-notice/shopify) ·
[Wix](https://oversia.ai/ai-notice/wix) ·
[Intercom](https://oversia.ai/ai-notice/intercom) ·
[Zendesk](https://oversia.ai/ai-notice/zendesk) ·
[Tidio](https://oversia.ai/ai-notice/tidio)

Want a free check of your site and a dated record? Start at [oversia.ai/ai-notice](https://oversia.ai/ai-notice).

Your AI assistant can write the notice too: connect `https://oversia.ai/mcp/free` and ask for an AI notice (`get_ai_notice`).

Not legal advice. The legal duty sits with whoever provides the chatbot.
