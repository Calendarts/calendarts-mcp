# Calendarts for AI programs

Darts for Claude Code, Cursor, Gemini CLI and every other program that speaks the [Model Context Protocol](https://modelcontextprotocol.io) and can send a key: PDC results since 1992, every visit and dart where a source has them, player statistics, checkouts, rankings, TV channels and forecasts.

The server is hosted, there is nothing to run: `https://api.calendarts.com/mcp`. Get a free key at <https://calendarts.com/account/api> and put it into `CALENDARTS_API_KEY`.

## Claude Code

As a plugin, with a skill for writing programs with the API:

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

## Gemini CLI

```bash
gemini extensions install https://github.com/Calendarts/calendarts-mcp
```

## Then ask

- Which leg turned the final of the World Matchplay 2026?
- Who is most likely to become world champion, and who has the easiest way to the final?
- How often does Gary Anderson hit double 16, and how often does the tour?
- Who would lose the Tour Card if the season ended now?
- I average 60. How many league players are better than me?

One tool call is one request of your account: 60 a minute and 50,000 a month, free of charge.

Calendarts is independent and does not belong to the PDC, the WDF or any other tour. Forecasts and odds are for information, not advice to bet. The code here is under the MIT licence.
