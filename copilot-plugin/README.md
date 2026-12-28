# AgentSMS for GitHub Copilot CLI

Lets Copilot send you a text message when a long task finishes, fails or needs a decision.

It contains the hosted AgentSMS server (https://agentsms.dev/mcp) and a `text-me` skill that covers when to offer a text and what to put in it. It runs no code on your computer.

## Use

Copilot CLI opens a sign-in page. Enter your US mobile number and reply 1 to the text you get. Then ask, for example:

- "Run the full test suite and text me the pass/fail count."
- "Upgrade the dependencies. If you need a decision from me, text me the question before you stop."

Copilot asks before it uses the tool. To allow only this one while you're away, start it with `copilot --allow-tool='agentsms(send_text)'`.

## Limits

- US mobile numbers only.
- Free for 3 texts a day to your own phone. A paid plan adds more texts and other people who opted in.
- AgentSMS receives the messages you ask it to send and your phone number, not the rest of the session. See https://agentsms.dev/privacy.
