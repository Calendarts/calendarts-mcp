# Darts MCP server: Calendarts for AI programs

Ask Claude about darts and get an answer from real data: who plays tonight and on which channel, who wins the title, every dart of a final, how good your own average is. PDC results since 1992, every visit and dart where a source has them, player statistics, checkouts, rankings, TV channels and forecasts, over the [Model Context Protocol](https://modelcontextprotocol.io).

The server is hosted, there is nothing to run: `https://api.calendarts.com/mcp`. Get a free key at <https://calendarts.com/account/api>.

## Claude on the web, the desktop and the phone

1. Open [Connectors](https://claude.ai/customize/connectors), choose **Add**, then **Add custom connector**.
2. Enter `https://api.calendarts.com/mcp`.
3. Choose **API key** and paste your key. If there is no such choice, add a request header `x-api-key` with your key.

On Team and Enterprise plans an owner adds it in the organization settings, and everybody shares that key.

## Claude Code

As a plugin, with a skill for writing programs with the API. Put your key into `CALENDARTS_API_KEY` first:

```
/plugin marketplace add Calendarts/calendarts-mcp
/plugin install calendarts@calendarts
```

Or only the server:

```bash
claude mcp add --transport http calendarts https://api.calendarts.com/mcp --header "Authorization: Bearer $CALENDARTS_API_KEY"
```

## Cursor

`~/.cursor/mcp.json`:

```json
{ "mcpServers": { "calendarts": { "url": "https://api.calendarts.com/mcp", "headers": { "Authorization": "Bearer YOUR_KEY" } } } }
```

## VS Code

`.vscode/mcp.json`. It asks for the key once and keeps it:

```json
{
  "inputs": [{ "id": "calendarts", "type": "promptString", "description": "Calendarts API key", "password": true }],
  "servers": { "calendarts": { "type": "http", "url": "https://api.calendarts.com/mcp", "headers": { "Authorization": "Bearer ${input:calendarts}" } } }
}
```

## Gemini CLI

```bash
gemini extensions install https://github.com/Calendarts/calendarts-mcp
```

## Then ask

- Who plays tonight, when on my clock, and on which channel in Germany?
- Who is most likely to become world champion, and whom could Luke Littler meet on the way to the final?
- Which leg turned the final of the World Matchplay 2026? Show me its last leg dart by dart.
- Who is the best in the world at double 16?
- How many major finals has James Wade lost?
- My average is 62. Is that good, and which checkouts should I practise?
- Which darts events are in Germany in 2027?
- Send a message to my server whenever a match ends.

## Ready questions

In Claude Code they are commands, elsewhere you choose them from the menu of the connector.

| | |
|---|---|
| `tonight` | Who plays today, when, on which channel, and which match to watch |
| `preview` | Favourite, form, meetings and what is at stake |
| `player` | Report on a player |
| `event` | How an event stands, or how it ended |
| `my-average` | Where your average stands, and what to practise |

## Good to know

Everything the [API](https://api.calendarts.com/docs) has is there as a tool. One call is one request of your account. The free plan has 100 a month, and [plans with more](https://calendarts.com/darts-api) begin at $19 a month. A wrong key is refused when you connect.

Calendarts is independent and does not belong to the PDC, the WDF or any other tour. Forecasts and odds are for information, not advice to bet. The code here is under the MIT licence.
