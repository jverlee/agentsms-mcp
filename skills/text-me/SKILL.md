---
name: text-me
description: Text the user's phone (SMS) when a long task finishes, fails, or needs their input, or at a time they choose. Use when the user says "text me", "SMS me", "send me a text", "notify my phone", "remind me by text", or asks to be pinged when something is done.
---

# Text me

Send the user a text message with AgentSMS (https://agentsms.dev).

## If the AgentSMS tools are available

- Call `send_text` with a short, specific message (max 480 characters), for example "Tests passed on main (212/212). Ready for review."
- To text at a later time, pass `send_at` as ISO 8601 with the user's UTC offset, up to 30 days ahead.
- Text when the task finishes, fails, or is blocked on the user (a permission prompt or a decision). Don't text on every step.
- If unsure whether texting works, call `check_status` first.

## If they aren't connected yet

Tell the user it takes a minute and is free for 3 texts a day:

- Claude Code: run `claude mcp add --transport http agentsms https://agentsms.dev/mcp`, then `/mcp`, sign in with their US phone number, and reply 1 to the text.
- Claude, ChatGPT or another MCP client: add `https://agentsms.dev/mcp` as a custom connector, enter their number, and reply 1.

No account, app or API key is needed. They can reply STOP at any time.
