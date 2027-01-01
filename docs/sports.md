# Sports

Sports shows what is on, the score, and where to watch. TMDB does not cover live events, so this section has its own data provider.

Version one is schedules, scores and links out. Live playback is planned for [milestone 6](roadmap.md#6-live-sports).

## Screen

| Row | Contents | Hidden when |
|---|---|---|
| Hero | Live or next games for followed teams, otherwise the biggest upcoming events | No events |
| Live Now | Games in progress, with score and clock | None, or no live data |
| Your Teams | Next and latest game for each followed team | Nothing followed |
| Today / Tomorrow | Schedule grouped by league, in local time | Empty |
| Leagues | League tiles that open schedules and, where available, standings | Never |
| Sports Documentaries | TMDB titles with sports keywords | Never |

**Game card:** 16:9, both team badges, score or start time, league, and a Live label while in progress. It uses the same shape and line at the bottom as the [continue card](design.md#home-rows).

**Game page:** teams, status, venue, score, broadcasters when known, Follow buttons and links to the official broadcaster or league.

Followed teams can also put a live game in Continue Watching on Home. This is off by default.

**Hide scores** is a global setting. It covers cards, pages, VoiceOver labels and notifications if those are ever added.

## Data

```swift
protocol SportsProvider: Sendable {
    var capabilities: SportsCapabilities { get }
    func leagues() async throws -> [League]
    func events(in league: LeagueID, on day: CalendarDate) async throws -> [SportsEvent]
    func live() async throws -> [SportsEvent]
}
```

TheSportsDB is the first candidate. Reviews describe a free personal tier of about 30 requests a minute with capped results, and live scores only on a paid plan. Confirm this on its own site before building.

Without live data, show start times and final results, and never present an old score as live. Show when data was last updated.

| Data | Refresh |
|---|---|
| Leagues, teams, badges | 7 days |
| Future schedule | 6 hours |
| Today's schedule | 15 minutes |
| Live scores, if available | 60 seconds while visible |

## Data model

Events use the provider's ID, such as `event:thesportsdb/12345`, and never share keys with TMDB titles. Followed teams and leagues sync. Events and scores are cache only. Games have no star ratings and do not affect recommendations.

## Live playback (milestone 6)

Live games play from channels you receive through your own tuner and Jellyfin Live TV. Otherwise, game pages link to the official broadcaster.

Prepare for it now, without building it:

- `PlaybackAsset` says whether it is on demand or live.
- Live sessions do not use percentage progress, the 90% watched rule, Next Episode or Caption Repair auto-fix.
- The timeline can represent a moving buffer with a live edge.
- Hide scores also hides game length and any timeline clue about overtime.
