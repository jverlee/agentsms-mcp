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

## Skill: text-me

[`skills/text-me/SKILL.md`](skills/text-me/SKILL.md) teaches Claude Code (and any agent that reads skills) when to text you: when a long task finishes, fails, or is waiting on you. Install it with the plugin above, or copy it into `~/.claude/skills/text-me/`. Then just say "text me when the tests pass."

## Tools

| Tool | What it does |
|---|---|
| `send_text(message, to?)` | Send a text to the user, or to an opted-in contact by name ("to": "Sarah"). Up to 480 characters. |
| `check_status()` | Whether texting is set up, the masked number, texts left. |
| `get_usage()` | Plan, texts left, and an upgrade/manage link. |
| `list_contacts()` | Other people you can text and their status. |
| `invite_contact(name, phone, your_name?)` | Pro: texts a specific person a fixed invite; they reply 1 to opt in. |
| `remove_contact(contact)` | Stop texting a contact. |

## Plans

- **Free:** 3 texts a day to yourself.
- **Pro:** $9/month for 500 texts, shared across up to 20 people who opted in (family, coworkers).

## Rules

Only people who opted in (replied 1) can be texted. No bulk, marketing or unsolicited texts. US mobile numbers only. Don't rely on SMS for emergencies.

Privacy: https://agentsms.dev/privacy · Terms: https://agentsms.dev/terms · Support: https://agentsms.dev/support

## License

The documentation and manifests in this repository are MIT licensed. The hosted service is proprietary.
