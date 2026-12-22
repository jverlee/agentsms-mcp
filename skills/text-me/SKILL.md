---
name: text-me
description: Send SMS texts with AgentSMS. Use when the user says "text me when ___", "send me a text", "SMS me", "notify my phone", "remind me by text", or "send a text to [name]". Also use when starting work that will run long while the user is likely to step away (a build, test suite, migration, research, or scheduled job), to offer one text when it finishes.
---

# Text me

Send text messages through the AgentSMS tools that come with this plugin.

## When to offer

Offer once, in one short line, when the work will take more than a few minutes or the user says they are stepping away. For example: "This will take a while. Want me to text you when it finishes?"

- Text only if the user says yes, or already asked for a text. An offer without an answer is not a yes.
- If they decline or ignore it, don't offer again in this conversation.
- Don't offer for quick tasks, or when the user has chosen another way to be notified.

## Sending

1. If you don't know whether texting is set up, call `check_status`. It also shows how many texts are left.
2. For "when ___" requests, do the work first, then call `send_text`. Send it when the work finishes, when it fails, or when it is blocked on the user, whichever they asked for. Send one text per event, not one per step.
3. Lead with the result and keep it to a sentence or two (480 characters at most). For example: "Tests passed on main (212/212). Ready for review."
4. For a later time, pass `send_at` as ISO 8601 with the user's UTC offset, up to 30 days ahead. `list_scheduled_texts` and `cancel_scheduled_text` manage these.
5. Tell the user what you sent. If a tool returns `user_message`, pass it and any link along as is.

Never put passwords, codes, keys or other secrets in a text.

## Texting someone else

Pass the person's name as `to`. They must have opted in first: with a Pro plan, `invite_contact` texts them an invite and they reply 1 to accept. Invite only a specific person the user asked for, using a number the user gave. Never text lists, and never send marketing.

## If AgentSMS isn't connected yet

The plugin already includes the server, so the user only needs to sign in:

- Claude Code: run `/mcp`, choose agentsms, and authenticate.
- Claude app: connect AgentSMS when prompted, or from the connector settings.

The sign-in page asks for their US mobile number, and they reply 1 to the confirmation text. No account, app or API key is needed. It's free for 3 texts a day, and they can reply STOP at any time.
