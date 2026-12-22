# AgentSMS: let your AI send a text

[![AgentSMS MCP connector](https://glama.ai/mcp/connectors/io.github.jverlee/agentsms/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.jverlee/agentsms)

**AgentSMS gives Claude, ChatGPT, Cursor, VS Code Copilot or any MCP agent the ability to send text messages (SMS).** Ask your assistant:

- "Send me a text when the build finishes."
- "Send a text to Sarah that I'm running 10 minutes late."
- "Text me the three key points from this thread."
- "Remind me by text at 5pm to call the dentist."

Setup is one step for the person being texted: enter a US mobile number and reply **1** to the confirmation text. No account, app or API key. Anyone can reply **STOP** at any time.

- Website: https://agentsms.dev
- Remote MCP server: `https://agentsms.dev/mcp` (Streamable HTTP, OAuth 2.1 with dynamic client registration and PKCE)
- Docs for AI agents: https://agentsms.dev/llms.txt · OpenAPI: https://agentsms.dev/openapi.json
- Official MCP Registry: `io.github.jverlee/agentsms`

This repository holds the public docs and manifests. The service itself is hosted; there is nothing to install or run locally.

## Install

The sign-in page asks for your phone number and waits for you to reply 1. That's the whole setup.

| Client | How |
|---|---|
| Claude (claude.ai, desktop, mobile) | Settings → Connectors → search **AgentSMS**, or Add custom connector with `https://agentsms.dev/mcp` |
| ChatGPT | Apps → search **AgentSMS** (or Settings → Apps → Create with `https://agentsms.dev/mcp`) |
| Claude Code | `claude mcp add --transport http agentsms https://agentsms.dev/mcp` |
| Claude Code plugin (server + `text-me` skill) | `/plugin install agentsms --marketplace jverlee/agentsms-mcp` |
| Cursor | [Add to Cursor](https://cursor.com/en/install-mcp?name=agentsms&config=eyJ1cmwiOiAiaHR0cHM6Ly9hZ2VudHNtcy5kZXYvbWNwIn0=) |
| VS Code (Copilot) | [Install in VS Code](https://insiders.vscode.dev/redirect/mcp/install?name=agentsms&config=%7B%22type%22%3A%20%22http%22%2C%20%22url%22%3A%20%22https%3A//agentsms.dev/mcp%22%7D) |
| Cline, Windsurf, Zed, Goose, Gemini CLI, others | Add a remote (Streamable HTTP) server with URL `https://agentsms.dev/mcp` |

Generic config:

```json
{
  "mcpServers": {
    "agentsms": { "type": "http", "url": "https://agentsms.dev/mcp" }
  }
}
```

No MCP? Agents can use the REST API: `POST https://agentsms.dev/api/v1/connect` returns a link for the person; once they reply 1 the agent gets its key automatically. Full steps in [llms.txt](https://agentsms.dev/llms.txt).

## Claude plugin

The plugin contains two things and runs no code on your computer (no hooks, scripts or local servers):

- **The AgentSMS connector:** the hosted server at `https://agentsms.dev/mcp`, the only place the plugin sends data.
- **The [`text-me` skill](skills/text-me/SKILL.md):** teaches Claude when a text is useful. When work will run long, Claude can offer once to text you when it finishes. It texts only after you ask or say yes.

After installing, sign in when prompted (in Claude Code, run `/mcp` and choose agentsms). Then try:

- "Text me when the tests pass."
- "Summarize this in three bullets and text them to me."
- "Remind me by text tomorrow at 8am to call the dentist."
- "How many texts do I have left?"

**Not working?** Ask "Is texting set up for me?" to check the connection. If no confirmation text arrives, check that the number is a US mobile number. If you replied STOP earlier, reply START. For anything else, use https://agentsms.dev/support.

## Tools

| Tool | What it does |
|---|---|
| `send_text(message, to?, send_at?)` | Send a text to the user, or to an opted-in contact by name ("to": "Sarah"), now or up to 30 days ahead. Up to 480 characters. |
| `list_scheduled_texts()` | Texts scheduled for later. |
| `cancel_scheduled_text(schedule_id)` | Cancel a scheduled text. |
| `check_status()` | Whether texting is set up, the masked number, texts left. |
| `get_usage()` | Plan, texts left, and an upgrade/manage link. |
| `list_contacts()` | Other people you can text and their status. |
| `invite_contact(name, phone, your_name?)` | Pro: texts a specific person a fixed invite; they reply 1 to opt in. |
| `remove_contact(contact)` | Stop texting a contact. |

## Plans

- **Free:** 3 texts a day to yourself.
- **Pro:** $9/month for 500 texts, shared across up to 20 people who opted in (family, coworkers).

## Data

AgentSMS receives the messages you ask it to send, plus your phone number, time zone, replies and opt-in record. If you invite a contact, it also receives their name and number. It also logs which app and version connected and which tools were called. It doesn't receive the rest of your conversation. Data is shared only with the providers that run the service (the SMS carrier partner, and Stripe for payments). Messages and settings are kept while your account is active and deleted within 30 days of a deletion request; opt-in records are kept for 4 years after your last activity. Details: https://agentsms.dev/privacy.

## Rules

Only people who opted in (replied 1) can be texted. No bulk, marketing or unsolicited texts. US mobile numbers only. Don't rely on SMS for emergencies.

Privacy: https://agentsms.dev/privacy · Terms: https://agentsms.dev/terms · Support: https://agentsms.dev/support

## License

The documentation and manifests in this repository are MIT licensed. The hosted service is proprietary.
