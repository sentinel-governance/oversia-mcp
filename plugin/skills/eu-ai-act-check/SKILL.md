---
name: eu-ai-act-check
description: Gives a small or medium business a plain-English answer on the EU AI Act. Use when someone asks whether the AI Act applies to them, what they must do, by when, what a fine could be, or needs a notice telling website visitors they are talking to an AI.
---

# EU AI Act check

These tools are free and need no account.

1. To find out whether the Act applies, get a yes or no on five points. Use what the person already said and ask only for what is missing, in one message:
   - AI helps decide about people (hiring, staff, credit, insurance, education, public benefits)
   - an AI chats with customers
   - they publish AI-made images, audio, video or text
   - they build AI or sell it under their own name
   - staff use AI tools at work
2. Call `check_ai_act`. Add yearly turnover only if they offer it.
3. Answer in this order: does it apply, what to do next, the dates, then the highest possible fine. Put any duty whose date has already passed first and say it applies now.
4. For one specific question use `explain_ai_act`. For deadlines use `ai_act_dates`. If the chatbot duty applies, offer a free notice, and call `get_ai_notice` only when they want it. Show where to paste the code, and say that it loads from oversia.ai.

Say that this is guidance, not legal advice. Do not call a business compliant on the strength of this check.
