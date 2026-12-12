# My teams: the fixture list

The app learns about a followed team's games from two places: the provider's guide, and a small
public file, the fixture list. The guide is often incomplete (no listings for event channels,
nothing past two days, titles like "NBA Basketball"), so the fixture list is what makes games show
up a week ahead with the broadcasters of every country. Neither needs an app update to change.

## Where it lives

`sports/fixtures.json` on the `main` branch of the public releases repository:

    https://raw.githubusercontent.com/mameneses/AKG-TV-releases/main/sports/fixtures.json

The address is a setting (Settings → My teams → Fixture list). Empty switches the file off and
leaves the guide as the only source.

The app fetches it at most every three hours while a team is followed: when the app opens, every
six hours in the background, and 35 minutes before each game. A fetch that fails, or returns
something that is not a fixture list, changes nothing: the last good copy stays in use.

## What the app does with it

The file is a hint. The app reads names and times from it and nothing else: it never opens an
address found in it, and text is cut to length and stripped of control characters on the way in.
Which of *your* channels carries a game is decided on the box, by comparing the broadcaster names
with your channel list and guide. The file holds only public sports information; nothing about a
viewer, a provider or a channel list goes into it or is sent anywhere to get it.

## Format

```json
{
  "version": 1,
  "updated": "2026-12-12T08:00:00Z",
  "games": [
    {
      "id": "nba-2026-12-15-gsw-lal",
      "teams": ["warriors"],
      "competition": "nba",
      "home": "Los Angeles Lakers",
      "away": "Golden State Warriors",
      "start": "2026-12-15T03:00:00Z",
      "broadcasters": [
        {"country": "US", "name": "ESPN"},
        {"country": "US", "name": "NBC Sports Bay Area"},
        {"country": "UK", "name": "Sky Sports NBA"}
      ]
    }
  ],
  "rights": {
    "laliga": [{"country": "US", "name": "ESPN Deportes", "channels": ["ESPN Deportes", "ESPN+"]}]
  }
}
```

| Field | Meaning |
| --- | --- |
| `updated` | When the file was written. Shown in Settings → My teams |
| `games[].id` | Any stable text. Keep it the same when a game's time changes. Without one, the app makes an id from the teams and the day |
| `games[].teams` | Which followed teams this is a game of: `warriors`, `barcelona`, or the id of a team added by name (its name in lower case with hyphens) |
| `games[].competition` | `nba`, `laliga`, `ucl`, `copa`, `supercopa`, or anything else. Decides how long the recording runs (a cup tie gets room for extra time and penalties) |
| `games[].home`, `away` | Full team names |
| `games[].start` | ISO-8601 with an offset, or seconds since 1970 |
| `games[].broadcasters` | Who shows *this* game, in any country. `name` is the channel as viewers know it ("TNT Sports 1", not "Warner Bros. Discovery"). A plain string works too |
| `rights` | Optional. Who usually shows a competition, per country, to add to or correct the table built into the app (`sports/Rights.kt`). `channels` are the channel names to look for |

Rules the app applies:

- A game that was in the file and is gone from it is dropped (postponed), with its scheduled
  recording. A file with no games at all for a team says nothing about that team.
- A game whose start moves keeps its row, the viewer's choices and its recording.
- At most 400 games are read, and the file may be at most 2 MB.

## The daily search

A scheduled Claude task writes the file once a day. It searches the web for each team's fixtures
over the next two weeks and for who broadcasts each game in every country it can find, then
commits `sports/fixtures.json` to the releases repository. Its instructions, for setting it up
again or changing the teams:

> Update `sports/fixtures.json` on the `main` branch of `mameneses/AKG-TV-releases`, in the format
> described in `docs/sports-fixtures.md` of this document's repository (copied below).
>
> 1. For each team (Golden State Warriors: id `warriors`; FC Barcelona men's football first team:
>    id `barcelona`), search the web for every competitive game in the next 14 days: opponent,
>    competition, home or away, and kick-off as a UTC time. Check each time against a second
>    source; league and club sites are best.
> 2. For each game, search for who broadcasts it in as many countries as you can find (United
>    States, Canada, United Kingdom, Spain, Portugal, France, Germany, Italy, Latin America, Middle
>    East and North Africa, Australia at least): national and local TV channels and the linear
>    channels of streaming services. Use the channel's name as it appears in a TV guide.
> 3. Keep the `id` of a game that is already in the file. Leave out a game you could not confirm
>    from two sources rather than guess; never invent a broadcaster.
> 4. If the search fails or finds nothing for a team, keep that team's games from the existing
>    file instead of removing them.
> 5. Write valid JSON, set `updated` to now, and commit only if the content changed. Put nothing
>    in the file but public sports information.

Without the task the feature still works from the guide and the built-in rights table; the file
can also be edited by hand.
