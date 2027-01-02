# AgentSMS: let your AI send a text

**AgentSMS lets Claude send text messages (SMS) to your phone, and to people you choose once they opt in.** Ask for it in plain words:

- "Text me when the tests pass."
- "Summarize this in three bullets and text them to me."
- "Remind me by text tomorrow at 8am to call the dentist."
- "Send a text to Sarah that I'm running 10 minutes late."
- "How many texts do I have left?"

## What the plugin contains

The plugin has two parts. It runs no code on your computer.

- **The AgentSMS connector.** This is the hosted service at https://agentsms.dev/mcp, and it is the only place the plugin sends data.
- **The text-me skill.** It teaches Claude when a text is useful. When work will run long, Claude can offer once to text you when it finishes. It texts only after you ask or say yes.

## Getting started

Connect AgentSMS when Claude asks you to. The sign-in page asks for your US mobile number, and you reply **1** to the confirmation text. That is the whole setup. There is no account or app. You can reply **STOP** at any time.

AgentSMS also works with ChatGPT, Cursor, VS Code and other assistants that accept remote servers. Setup guides are at https://agentsms.dev/guides.

## Texting family, friends and teammates

On the Pro plan, Claude can also text up to 20 people, including you. It isn't for advertising or mass texts, so each person has to agree first by replying 1 to an invite. After that, ask for a text to them by name.

Texts come from AgentSMS's own number, not yours. A text to someone else starts with who sent it, for example "Sam's Claude:", so they know it was written by your AI.

## What Claude can do

| Tool | What it does |
|---|---|
| send_text | Sends a text to you, or by name to someone who opted in, now or up to 30 days ahead. Up to 480 characters. |
| list_scheduled_texts | Shows texts waiting to be sent. |
| cancel_scheduled_text | Cancels a waiting text. |
| check_status | Shows whether texting is set up, your masked number and the texts you have left. |
| get_usage | Shows your plan and the texts you have left, with a link to manage it. |
| list_contacts | Shows the other people you can text and their status. |
| invite_contact | Pro plan: texts one person a fixed invite. They reply 1 to opt in. |
| remove_contact | Stops texting a person. |

## Plans

The free plan sends 3 texts a day to yourself. The Pro plan adds more texts and other people who opted in. Details are at https://agentsms.dev.

## Data

AgentSMS receives the messages you ask it to send, plus your phone number, time zone, replies and opt-in record. If you invite someone, it also receives their name and number. It logs which app and version connected and which tools were used. It does not receive the rest of your conversation.

Data is shared only with the providers that run the service: the SMS carrier partner, and Stripe for payments. Messages and preferences are kept while your account is active and deleted within 30 days of a deletion request. Opt-in records are kept for 4 years after your last activity.

## Rules

Only people who opted in by replying 1 can be texted. No bulk, marketing or unsolicited texts. US mobile numbers only. Don't rely on SMS for emergencies.

## Help

Ask "Is texting set up for me?" to check the connection. If no confirmation text arrives, check that the number is a US mobile number. If you replied STOP earlier, reply START.

- Support: https://agentsms.dev/support
- Privacy: https://agentsms.dev/privacy
- Terms: https://agentsms.dev/terms

## License

The files in this repository are MIT licensed. The hosted service is proprietary.
