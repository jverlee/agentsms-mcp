# Installing AgentSMS (for AI agents such as Cline)

AgentSMS is a hosted remote MCP server. Nothing to download or build.

1. Add a remote MCP server named `agentsms` with transport Streamable HTTP and URL `https://agentsms.dev/mcp`.
   Example config:
   ```json
   { "mcpServers": { "agentsms": { "type": "streamableHttp", "url": "https://agentsms.dev/mcp" } } }
   ```
2. Connect. The OAuth sign-in page opens in the browser and asks the user for their US mobile number.
3. The user replies 1 to the confirmation text. The connection becomes active automatically. No API key is needed.
4. Test: call `check_status`, then `send_text` with a short message such as "AgentSMS is set up."

If the client can't do OAuth, use the REST API instead (no MCP needed): see https://agentsms.dev/llms.txt.
