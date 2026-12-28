# Calendarts Darts API

> Darts as data: every tournament since 1992, results, every visit and dart where a source has them, figures counted from them, rankings, records, TV channels, and forecasts that keep their own record. Free: 100 requests a month, 10 a minute, no card. Plans with more begin at $19 a month.

- Address: https://api.calendarts.com/v1
- Key: from https://calendarts.com/account/api, free and without a card. Send it as `Authorization: Bearer KEY`
- OpenAPI 3.1: https://api.calendarts.com/openapi.json
- Reference for people: https://api.calendarts.com/docs
- One endpoint with parameters, fields and an example: https://api.calendarts.com/docs/NAME.md, with the name that stands in brackets below
- What it is good for, and other providers beside it: https://calendarts.com/llms-full.txt
- MCP server: https://api.calendarts.com/mcp (Streamable HTTP, the same key as a bearer token)
- Live scores over a WebSocket (Pro and Business): wss://live.calendarts.com with the same key as a bearer token. Every dart of the match on stage at the television events of the PDC, with points left, averages and 180s; every frame is the whole state, in the form of `scores` in /v1/live

## How it works

- Every answer is `{"data": …, "page"?: {"limit", "next"}, "meta"?: …}`. Every refusal is `{"error": {"code", "message", "docs", "request_id"}}`.
- Lists: `limit` up to 100, then `cursor` = `page.next` until it is null.
- Players can be named: `/players/luke-littler`. Events by series and year: `/events/world-matchplay-2026`; a series alone is the edition that is running, next or last.
- A match has two `sides`, always in the same order. `winner` is 1 or 2.
- Times are ISO 8601 in UTC, days are YYYY-MM-DD, money is in pounds, shares go from 0 to 1.
- `null` means "not known", never "none". Every figure says whether it is professional or amateur.
- Darts are written T20, D16, 5, 25, Bull, Miss.
- An unknown parameter is an error.

## Plans

Prices in US dollars, without the tax of the buyer's country. A year costs ten months. All plans reach back to 1992.

- Free: $0, no card. 100 requests a month, 10 a minute, 1 key, no webhooks, 39 of 64 endpoints.
- Hobby: $19 a month or $190 a year. 30,000 requests a month, 60 a minute, 5 keys, no webhooks, 52 of 64 endpoints.
- Pro: $49 a month or $490 a year. 200,000 requests a month, 300 a minute, 5 keys, 10 webhooks, 64 of 64 endpoints.
- Business: $149 a month or $1490 a year. 1,000,000 requests a month, 600 a minute, 5 keys, 10 webhooks, 64 of 64 endpoints.

What needs more than Free says so below. Terms and refunds: https://calendarts.com/darts-api/terms

## Events

Tournaments with format, draw, prize money, TV channels and title chances.

- `GET /v1/events` [listEvents]: List events. Every tournament since 1992: majors, Premier League nights, European Tour, floor events, women, MODUS, seniors and the federations. Without days it begins today and goes forward; with `when=over` it goes back from today. Parameters: when, from, to, series, kind, level, televised, ranked, country, q.
- `GET /v1/events/{event}` [getEvent]: One event. Everything around one tournament: place, prize fund, the format and the prize money of each round, how far it is, and the next match.
- `GET /v1/events/{event}/matches` [listEventMatches]: Matches of an event. In the order of play. Parameters: round, throws.
- `GET /v1/events/{event}/draw` [getEventDraw]: The draw. The knockout as a tree and the tables of the groups. In `knockout`, matches 2k and 2k+1 of one round lead to match k of the next, so a bracket can be painted without any further thought. It is `null` where nothing can be drawn: at the UK Open there is a new draw after every round.
- `GET /v1/events/{event}/stats` [getEventStats]: Figures of an event. (Plan: Hobby.) Who scored best at one tournament: match averages, 180s, checkouts, and the totals of all. From the published figures of each match.
- `GET /v1/events/{event}/forecast` [getEventForecast]: Title chances. (Plan: Pro.) The chance of every player left to win each round and the title, worked out exactly from the draw and our form rating, new after every match. For ranking events also the chance to end in the top 16, 32 and 64 of the world. `null` when the draw is not made or the event is over.
- `GET /v1/events/{event}/prize-money` [getEventPrizeMoney]: Prize money. (Plan: Hobby.) What each round pays and what every player has for certain. While an event runs, whoever is still in has the money of the round they have reached.
- `GET /v1/events/{event}/channels` [getEventChannels]: TV and streams by country. Who shows an event where, for 80 countries. Kept by hand, every entry with its source; last checked on 2026-12-25. An empty list means that we do not know of a broadcaster, not that there is none. Parameters: country.
- `GET /v1/series` [listSeries]: The events that come every year. What each one is, how it is played, and whether it counts for the world ranking.
- `GET /v1/series/{series}` [getSeries]: Every winner of an event. The editions of one event with winner, runner-up and the score of the final, the newest first, and who won it most often. `most_titles` counts all years, also when `editions` is cut. A title of the Premier League is its finals night; the nights before it are editions too. Parameters: year.
- `GET /v1/venues` [listVenues]: Venues. Halls where the PDC has played at least twice or will play, the busiest first. Parameters: q.
- `GET /v1/events/{event}/players` [listEventPlayers]: Who is in it. The field of an event: every player with the place in the world ranking and in our form rating, how far they came, and who is still in. Those who came furthest stand first, then by world ranking. Empty until the draw or the first matches are known. Parameters: still_in, country.
- `GET /v1/events/{event}/path/{player}` [getEventPath]: The road to the title. (Plan: Hobby.) Whom a player would meet on the way to the final: for every round still to be won the possible opponents, how likely each of them is, and the chance to beat them. Worked out from the draw and our form rating, new after every match. `null` when the draw is not made, when there is a new draw after every round, or when the event is over.

## Matches

Results, legs, every visit and dart, and win chances.

- `GET /v1/schedule` [getSchedule]: Who plays today, when and where to watch. One day of darts in order of play, on your clock: every professional event with its sessions, the starting times on your clock, results as they come, and with `country` who shows it there. `next_day` says when darts goes on, so an empty day has an answer too. A session belongs to the day it begins, also when it goes on after midnight where you are. Matches after the first of a session start when the one before is over, so their times are an estimate. Parameters: date, timezone, country.
- `GET /v1/matches` [listMatches]: List matches. Results and fixtures by day, event, player or pair. Without any of these it answers with the matches of yesterday, today and tomorrow. A span of days can be 92 days long, unless there is a player or an event as well. Parameters: from, to, event, series, player, opponent, round, kind, status, level, throws, order.
- `GET /v1/live` [getLive]: What is on now. Matches being played, what comes next, and what ended in the last six hours. `scores` has the match on stage at the television events of the PDC: sets, legs, points left, averages and 180s, and from Hobby on the leg on the board with every dart (`leg`). Other events have results only. The result itself is in `just_finished` a minute or some after the last dart. While somebody plays, ask every ten seconds at most. Pro and Business have every dart without asking, over `wss://live.calendarts.com`; a webhook for `match.finished` tells you of results.
- `GET /v1/matches/{match}` [getMatch]: One match. The result with both averages, the score of each set, what was at stake, and how many independent sources agree on it.
- `GET /v1/matches/{match}/legs` [getMatchLegs]: Leg by leg. Who began and who won each leg, in how many darts, with which checkout, and what the loser missed.
- `GET /v1/matches/{match}/visits` [getMatchVisits]: Every visit, every dart. (Plan: Hobby.) The whole match as it was thrown. `darts` are the single darts where a source has them: `T20`, `D16`, `5`, `25`, `Bull`, `Miss`, `Bounce-out`. After a bust they are often not recorded. Not every match has throws: `has` says so in every list, and `throws=true` leaves the others out. Parameters: set.
- `GET /v1/matches/{match}/win-chance` [getMatchChances]: Win chance through the match. (Plan: Pro.) The chance of side 1 before the first dart and after every leg, and the legs that turned the match. Worked out from the format, who throws first, and how strong both are. `basis=rating` takes our form rating of today, so for an old match it knows more than anybody did then; `basis=even` treats both as equal and shows only what the score meant. Parameters: basis.
- `GET /v1/matches/{match}/preview` [getMatchPreview]: Before the match. (Plan: Pro.) All one needs for a preview in one answer: who is favourite and by how much, the likely scores, form, earlier meetings, averages, and what a win would do to the world ranking. For a match that is over it shows form and meetings as they were then.
- `GET /v1/matches/{match}/odds` [getMatchOdds]: Odds. (Plan: Pro.) One consensus of the prices we have seen, the margin taken out: at first sight, latest before the start, and how it moved. Also over and under for 180s, sets and the highest checkout. We do not say whose prices they are. Kept since 24 December 2026. For information, not advice.

## Players

Profiles, figures per year, doubles, checkouts, form and titles.

- `GET /v1/players` [listPlayers]: List and search players. About twenty thousand professionals, past and present, the best earners first. Players who are known only from leagues are private people and not in it. Parameters: q, country, tour_card, left_handed, sort.
- `GET /v1/players/{player}` [getPlayer]: One player. Who it is and where they stand: next match, nickname, walk-on song, darts, Tour Card years, places in all rankings, titles, nine-darters, form. The birthday of anybody under 18 is left out.
- `GET /v1/players/{player}/stats` [getPlayerStats]: Figures by year. Results, averages, first nine, holds and breaks, 180s and checkouts for every calendar year, and all years together. Professional and amateur events are never added up. Parameters: year.
- `GET /v1/players/{player}/form` [getPlayerForm]: Form. The last professional matches, the run a player is on, how the average moves, and where our form rating has them. The rating comes from results alone and checks its own forecasts, see /rankings/form. Parameters: last.
- `GET /v1/players/{player}/doubles` [getPlayerDoubles]: Doubles. (Plan: Hobby.) How often each double is tried and hit, beside all professionals together. A dart counts as thrown at a double when the player could have won the leg with it there, wherever it landed. Only from matches with single darts.
- `GET /v1/players/{player}/checkouts` [getPlayerCheckouts]: Checkouts by score. (Plan: Pro.) What happens when this player stands on 2 to 170: how many visits began there and how many ended the leg. In ranges, and score by score. Parameters: last.
- `GET /v1/players/{player}/board` [getPlayerBoard]: Where the darts land. (Plan: Pro.) Every bed of the board with how many darts of the last matches hit it, ready for a heat map, and how the visits score. Beds: `T20`, `D16`, `5`, `25`, `Bull`, `Miss`. Parameters: last.
- `GET /v1/players/{player}/titles` [getPlayerTitles]: Titles. Every event of the PDC this player won, newest first, and the PDC's own count by category, nine-darters among them. Its category "Senior PDC Titles" is the sum of Premier, World Series and ProTour.
- `GET /v1/players/{player}/rankings` [getPlayerRankings]: Ranking history. (Plan: Hobby.) The place in each official list on every day we have it. We keep them since 24 December 2026, older ones are not published anywhere. Parameters: ranking.
- `GET /v1/players/{player}/rivals` [getPlayerRivals]: Most frequent opponents. Whom this player met most often in events of the PDC, and how it went.
- `GET /v1/players/{player}/media` [getPlayerMedia]: Free photos. Freely licensed photos from Wikimedia Commons with author and licence. You may use them when you name both. Official photos belong to the PDC and are not part of the API.
- `GET /v1/head-to-head/{player}/{opponent}` [getHeadToHead]: Head-to-head. Two players side by side: every professional match they played against each other, form, ranking, averages, and who would win today over eleven legs.
- `GET /v1/predict` [predict]: Predict any match. (Plan: Pro.) Two players and a format: the chance of each, the likely final scores and the expected length. Works for pairings that were never played. Both need 30 professional matches in our ratings and one in the last two years. Parameters: player (needed), opponent (needed), best_of, unit.
- `GET /v1/players/{player}/clutch` [getPlayerClutch]: Under pressure. (Plan: Hobby.) How a player does when it is close: matches that went to the last leg or set, comebacks from three or more legs behind and leads of three lost, wins without losing a leg or set, and the same against them. All professional matches with a score; comebacks only from matches in legs whose legs we know one by one. Parameters: year.
- `GET /v1/compare` [comparePlayers]: Compare players. (Plan: Hobby.) Two to six players side by side in one answer: ranking, prize money, form, titles, nine-darters, and the figures of this season and of the whole career. For two of them and their meetings see /head-to-head. Parameters: players (needed).
- `GET /v1/walk-on-songs` [listWalkOnSongs]: Walk-on songs. What is played when a player walks on, for everybody of the tour whose song we know, the best earners first. Parameters: q, country.

## Rankings

The official lists, the live ranking, the Tour Card race and our form rating.

- `GET /v1/rankings` [listRankings]: The rankings. What each official list counts, and what it decides.
- `GET /v1/rankings/live` [getLiveRanking]: Live world ranking. (Plan: Hobby.) The world ranking as it would be if the running big event ended now: its prize money counted in, that of two years ago taken out. New after every match. Between ranking events it is the official list, and `event` is null.
- `GET /v1/rankings/form` [getFormRanking]: Form rating. (Plan: Hobby.) Who is best right now, whatever they earned. One number per player from every professional result since 1992, moved after each match by how many legs more or less than expected were won. `beats_top_32` is the chance to beat an average player of the top 32 over eleven legs. In `meta` stands how often its forecasts were right.
- `GET /v1/rankings/tour-cards` [getTourCardRace]: Tour Card race. (Plan: Hobby.) Who keeps the licence to play on the tour if the season ended now. The first 64 of the world ranking are safe; a card in its first year stays anyway; the others have to go to Q-School. Live while a ranking event runs.
- `GET /v1/rankings/qualification/{event}` [getQualification]: Who would qualify. (Plan: Pro.) The field of a big event if the rankings decided it today, and the next six who miss out.
- `GET /v1/rankings/{ranking}` [getRanking]: One ranking. The newest official list of the PDC, or the one of an earlier day. We keep every list since 24 December 2026. Parameters: date.

## Statistics

Leaderboards, records, checkouts and averages of the tour.

- `GET /v1/leaderboards/{measure}` [getLeaderboard]: Leaderboards. The best of a year, or of all years, by one of eleven measures. Events of the PDC. Measures from throws count only matches whose throws we have; `matches` says how many that are. Parameters: year, min_matches, tour_card, country.
- `GET /v1/leaderboards/doubles/{double}` [getDoublesLeaderboard]: Best on a double. (Plan: Hobby.) Who hits this double most often, of all professionals who tried it at least 40 times. All years together. Parameters: min_thrown.
- `GET /v1/records/{record}` [getRecords]: Records. `nine-darters`: Every perfect leg whose throws we have, newest first. `checkouts-of-170`: Every time the highest finish was hit, as far as we have the throws, newest first. `averages`: The sixty best, in matches of six won legs or three won sets at least. `most-maximums`: The forty best of one player in one match. Parameters: player, year.
- `GET /v1/records/careers` [getCareerRecords]: Careers. The forty players with the most titles and the forty with the most nine-darters, as the PDC counts them. Parameters: by.
- `GET /v1/checkouts` [listCheckouts]: The checkout table. Every score from 2 to 170: the usual way to finish it, and how often professionals and amateurs really do, counted from all throws we have.
- `GET /v1/checkouts/{left}` [getCheckout]: One checkout. How to finish a score, how often it works, and where the first dart of professionals lands.
- `GET /v1/averages/{average}` [compareAverage]: How good is an average?. Where a three-dart average stands among professionals and among league players, for "you throw better than 62% of league players". Every player with at least 600 darts counts once.
- `GET /v1/countries` [listCountries]: Countries. Every nation with professionals: how many, how many hold a Tour Card or stand in the top 64, and the best one. Codes are ISO 3166; England, Scotland, Wales and Northern Ireland play for themselves.
- `GET /v1/on-this-day` [getOnThisDay]: On this day. What happened on a day of the year: big finals of the PDC, nine-darters whose throws we have, and birthdays of players. Something to post every morning. Birthdays of anybody under 18 are left out. Parameters: day.
- `GET /v1/seasons/{year}` [getSeason]: A year in numbers. One year of the PDC on one page: who won the big events, who won most, the best averages, most 180s and wins, and every nine-darter whose throws we have.
- `GET /v1/glossary` [getGlossary]: The words of darts. What checkout, bogey number, Tour Card or madhouse mean, in plain English. For tooltips, for newcomers, and for programs that have to explain darts. Parameters: q.

## Tools

Search, changes, coverage and your use.

- `GET /v1/search` [search]: Search. Players, events and series by words of their name, events also by year, venue and city: `littler`, `uk open 2025`, `alexandra palace`. The quickest way from a name to a number. Parameters: q (needed).
- `GET /v1/changes` [listChanges]: What changed. (Plan: Hobby.) Everything that happened, in the order we noticed it, for thirty days. Remember `page.next` and ask with it again: you get only what is new, and nothing twice. The same comes by webhook. Kinds: `match.scheduled` (Both players of a match ahead are known, or one of them changed), `match.moved` (A match ahead has another starting time), `match.started` (A match has begun, by the schedule or because the source says so), `match.finished` (A match has its result), `match.corrected` (The result of a finished match changed), `match.cancelled` (A match will not be played), `match.nine_darter` (Somebody won a leg with nine darts. Comes with the throws, some time after the result), `event.finished` (An event has a winner), `ranking.updated` (The PDC published a new list). Parameters: kind, since.
- `GET /v1/coverage` [getCoverage]: What we have. Year by year how many events and matches there are, and for how many of them averages, visits and single darts are known. The archive is still being filled, so these numbers grow; each year is counted once a week. Leagues and clubs are not in it.
- `GET /v1/usage` [getUsage]: Your use. Your plan, and how much of this month is used. Asking counts as a request too.
- `GET /v1/plans` [listPlans]: Plans. What the plans cost and allow. Prices are in US dollars, without the tax of your country. All plans reach back to 1992. Needs no key.

## Webhooks

We call you when something happens.

- `GET /v1/webhooks` [listWebhooks]: Your webhooks. (Plan: Pro.) All addresses we call for you, and how it goes.
- `POST /v1/webhooks` [createWebhook]: Add a webhook. (Plan: Pro.) An address of yours that we call within about a minute after something changed. The answer has the secret, and it is shown only this once. We send a POST with JSON: `{"id": 812, "kind": "match.finished", "at": "…", "match_id": 856, "event_id": 229, "data": {…}}`. Answer with any 2xx within five seconds. Otherwise we try again, more and more seldom, for three days. Every call is signed as standardwebhooks.com says, so a library of your language can check it: the header `webhook-signature` is `v1,` and the base64 HMAC-SHA256 of `webhook-id`, `webhook-timestamp` and the raw body, joined by dots, with your secret (the part after `whsec_`, base64) as the key. A call that comes twice has the same `webhook-id`. Parameters: url (needed), kinds.
- `DELETE /v1/webhooks/{id}` [deleteWebhook]: Delete a webhook. (Plan: Pro.) We stop calling at once.
- `POST /v1/webhooks/{id}/test` [testWebhook]: Try a webhook. (Plan: Pro.) We call it now, with a made-up message of the kind `test`, and tell you what your server answered.
