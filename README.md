# Unlimited Email Verifier MCP server

Check email addresses from ChatGPT, Claude, Cursor or any MCP client, on a fixed monthly plan. Every plan is
unlimited; plans differ only in speed.

Each address comes back **valid**, **invalid**, **risky** or **unknown**, with a short reason such as `catch_all`,
`role_account`, `disposable` or `mailbox_not_found`.

- Endpoint: `https://mcp.unlimitedemailverifier.com/mcp` (streamable HTTP)
- Sign-in: OAuth 2.1 with dynamic client registration, or an API key as `Authorization: Bearer uev_...`
- Official MCP Registry: `com.unlimitedemailverifier/unlimitedemailverifier`
- Website: https://unlimitedemailverifier.com
- Docs: https://unlimitedemailverifier.com/docs

## Connect

**Claude**: Settings, Connectors, Add custom connector, URL `https://mcp.unlimitedemailverifier.com/mcp`, then sign
in and approve.

**ChatGPT**: Settings, Apps and Connectors, Advanced, Developer mode, Create, URL
`https://mcp.unlimitedemailverifier.com/mcp`.

**Claude Code**:

```bash
claude mcp add --transport http unlimited-email-verifier https://mcp.unlimitedemailverifier.com/mcp
```

**Cursor, Windsurf, VS Code and other clients** (`mcp.json`):

```json
{
  "mcpServers": {
    "unlimited-email-verifier": {
      "url": "https://mcp.unlimitedemailverifier.com/mcp"
    }
  }
}
```

**With an API key** (scripts, agents, clients without OAuth): create a key in the app under API keys and send it as a
header.

```json
{
  "mcpServers": {
    "unlimited-email-verifier": {
      "url": "https://mcp.unlimitedemailverifier.com/mcp",
      "headers": { "Authorization": "Bearer uev_your_key" }
    }
  }
}
```

## Tools

| Tool | What it does | Read only |
| --- | --- | --- |
| `verify_email` | Checks one address and answers at once | no |
| `start_bulk` | Starts a list as a background job | no |
| `get_job` | Job status and counts, plus paged per-address results | yes |
| `get_usage` | Your plan and speed | yes |
| `health` | Whether the service is up | yes |
| `search` | Help articles and jobs by id | yes |
| `fetch` | Full help article or job summary by id | yes |

No tool deletes anything, and no tool spends money: every plan is a fixed price.

## Things to ask

- "Verify maya.chen@amazon.com."
- "Here are 40 signups from this week. Which ones should I drop?"
- "Check every address in this CSV and give me only the valid ones."
- "Which of these are role addresses like info@ or sales@?"

## Plans

Every plan is unlimited. Plans differ only in how many addresses per minute you can check. Details on
https://unlimitedemailverifier.com/pricing.

## Privacy and terms

- Privacy: https://unlimitedemailverifier.com/privacy
- Terms: https://unlimitedemailverifier.com/terms
