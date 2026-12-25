---
name: darts-data
description: Darts data from the Calendarts API (PDC results since 1992, legs, visits and single darts, player statistics, checkouts, rankings, TV channels, win chances and title forecasts). Use when a question or a program needs darts results, players, averages, checkouts, rankings, head-to-heads or predictions, or when code should call api.calendarts.com.
---

# Darts data

Two ways to the same data:

1. **The MCP server `calendarts`**, when its tools are there (`get_match`, `get_player`, `predict_match`, …). Use it to answer a question.
2. **The REST API** at `https://api.calendarts.com/v1`, when you write a program. The key is in `CALENDARTS_API_KEY` and goes into `Authorization: Bearer`. A free one: https://calendarts.com/account/api

All endpoints with their parameters: [endpoints.md](endpoints.md). Every field: https://api.calendarts.com/openapi.json

## What to know first

- Names work: `luke-littler`, `world-matchplay-2026`, `german-darts-championship-2026`. A series alone, `world-championship`, is the edition that is running, next or last. The World Championship goes by the year of its final. When a name is not found, use search.
- A match has two `sides`, always in the same order. `winner` is 1 or 2.
- Over MCP the answers are shorter than over HTTP: a player is a name, a score is `11-7` in the order of `players`, money has its sign, and a field that is missing is not known.
- `null` means "not known". Say so. Never fill it in from memory, and never work out a leg order from a final score.
- Every figure is professional or amateur, and many say how many matches they are counted from (`counted`, `matches_with_throws`). Pass that on.
- Shares go from 0 to 1, times are UTC, money is in pounds.
- An unknown parameter is an error that lists the right ones.
- 60 requests a minute and 50,000 a month for each account. To follow results use `/v1/changes` with its cursor, or a webhook, and do not ask for everything again and again.

## Where to look

| Question | Endpoint |
|---|---|
| Who plays today, when, on which channel | `/schedule?country=DE&timezone=Europe/Berlin` |
| What is on now, what was the result | `/live`, `/matches`, `/events/{event}/matches` |
| All finals of a player, won and lost | `/matches?player=…&round=Final&kind=major` |
| How did a match go | `/matches/{match}`, then `/legs`, `/visits`, `/win-chance` |
| Who will win | `/matches/{match}/preview`, `/predict`, `/events/{event}/forecast`, `/events/{event}/path/{player}` |
| How good is a player | `/players/{player}`, then `/stats`, `/form`, `/doubles`, `/checkouts`, `/board` |
| Two players, several players | `/head-to-head/{player}/{opponent}`, `/compare?players=…` |
| How good is an average, how to finish a score | `/averages/{average}`, `/checkouts/{left}` |
| Best of a year, records | `/leaderboards/{measure}`, `/records/{record}` |
| Rankings, Tour Cards | `/rankings/{ranking}`, `/rankings/live`, `/rankings/tour-cards` |
| Where to watch | `/events/{event}/channels?country=GB` |

Forecasts and odds are for information, not advice to bet. When you publish something with this data, name calendarts.com as the source.
