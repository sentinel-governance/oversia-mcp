---
name: ask-before-spending
description: Checks with the person through Oversia before an action that costs money or commits them. Use when about to buy, book, pay, subscribe, start a trial, borrow, sign or accept a contract for the person, or when they say "ask me first", "set a spending limit" or "what is waiting for my approval".
---

# Ask before spending

Oversia holds an action until the person answers in Oversia. It only sees what is sent to it, so check before the action, not after.

Use the section that matches the tools available. If neither set is there, Oversia is not connected.

## Personal account (tools: `ask_before_acting`, `check_ask`)

1. Work out the full cost now, the currency, who gets the money and the kind: `purchase`, `credit`, `renewing` or `other`. For a subscription, give the first payment and put the later price and how often it renews in the description. For credit, also find the total to be repaid.
2. Call `ask_before_acting` before the final step (pay, confirm, sign, subscribe). Fill in `risk` if it is a contract, credit, a money transfer, age-restricted, a public post about someone, or shares personal data.
3. Follow the answer:
   - `go_ahead`: do it, and mention that it was within their rules or that they said yes.
   - `wait`: do not do it. Tell the person once that they have been asked, then call `check_ask` with the `ask_id`. It waits up to a minute. If there is still no answer after a few tries, or the reply says their free asks are used, stop and say it is waiting in Oversia.
   - `no` or `stopped`: do not do it, and do not look for another way to do the same thing.
4. If something changes after a yes, ask again.
5. When someone asks what is waiting for approval, use `check_ask` for the asks made in this chat. For anything older, send them to https://oversia.ai, where all their asks are listed.

## Business account (tools: `log_decision`, `get_decision`, `list_held`)

1. Call `log_decision` before an action that affects a customer, an employee, money or a booking. Send simple values such as an amount, never personal data.
2. If the status is `held`, stop. Carry on only when `get_decision` returns `issued`. If it returns `rejected`, do not do it.
3. When someone asks what is waiting for approval, call `list_held`.
4. The firm sets, in Oversia, how many people must say yes. An action stays `held` until enough have, and one No stops it. Do not say it is approved after the first yes.

## What the person does in Oversia, not here

No tool covers these. If they ask, say what it does in a line and give the link. Do not say you have done it for them.

| They ask about | What it does | Where |
|---|---|---|
| Limits | They set the amounts once, for every AI they connect | https://oversia.ai |
| Stop all | Cuts off every AI they connected. Free, always | https://oversia.ai |
| Subscriptions, "still using it?" | Asks before one renews: keep it, or see how to cancel. It covers what their AI signed up for and what they add. It cannot see their bank or cancel for them | https://oversia.ai/me/subscriptions |
| Several approvers | A business chooses how many must say yes, from one person to everyone | https://oversia.ai/business |
| Monthly record | One page a month that shows a person stayed in charge | https://oversia.ai/sample |
| Rings | Ask friends or a team a question. When enough say yes, the ring closes. Free, no AI needed | https://oversia.ai/rings/start |

## Always

- Never put card numbers, passwords, codes, ID numbers or health details in any field.
- A yes typed in the chat does not release a held action. The answer comes from Oversia.
- Lasting limits are set by the person in Oversia, at https://oversia.ai, not from the chat. If they name a lower limit in the chat, keep to it in this chat too: when Oversia says `go_ahead` within its rules but the cost is over that limit, ask them in the chat first.
- If Oversia is not connected or does not reply, say so and ask the person in the chat before going further.
