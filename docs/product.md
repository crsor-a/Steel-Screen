# Product

Steel Screen puts everything you watch in one quiet, native app. It is built for one person on their own Mac, iPhone, iPad and browser.

## Principles

1. **Artwork leads.** The interface stays out of the way.
2. **Local first.** Browsing history, watchlist and progress work with no server.
3. **One action, one place.** `+` always means watchlist. Play always means the best available source.
4. **Explain the magic.** Recommendations, source choice and caption fixes show their reasons.
5. **Everything is replaceable.** Sources, subtitle providers and sync sit behind interfaces.

## Screens

| Screen | Contents |
|---|---|
| Home | Hero carousel and [rows](catalog.md#home-rows) |
| Movies / Shows | Hero, filters and rows for one type; see [Screens](screens.md#movies-and-shows) |
| Sports | Schedules, scores, followed teams and where to watch; see [Sports](sports.md) |
| Search | Titles, people and your notes; see [Screens](screens.md#search) |
| Library | Watchlist, Watching, Watched and Rated; see [Screens](screens.md#library) |
| Title | Play, `+`, rating, episodes, trailers, related, cast, how to watch and details; see [Title page](title-page.md) |
| Player | Slim glass control bar, fine scrubbing, episode panel, captions, source and quality; see [Player](player.md#interface) |
| Sources | Opened from the profile circle; see [Screens](screens.md#sources) |
| Settings | Full customization; see [Settings](settings.md) |
| First launch | Four short steps; see [Screens](screens.md#first-launch) |

## Key flows

### Play something
1. Press Play on a title or episode.
2. The app asks enabled sources whether they have it, favorites first.
3. With one good match, playback starts. With several, the best starts and the rest sit in a source menu.
4. With none, the where-to-watch links come forward alongside Add Source.

### Leave and come back
1. Stop anywhere, on any device.
2. The title moves to the front of Continue Watching with its remaining time.
3. Resume opens the same source and version, rewound five seconds.

### Watch in another app
1. Choose a service on the title page; its web link opens, and iOS may hand it to the installed app.
2. External apps report nothing back. On return, one dismissible prompt asks: **Finished**, **Still watching**, or **Not now**.

### Finish and rate
1. A movie or season finale offers five stars during the credits.
2. Rating is always optional and editable from Your Rating on the title page, where you can also write a private note.
3. Finished titles leave the watchlist. This can be turned off.

### Fix captions
1. Open the captions button in the player, then Caption Repair.
2. Nudge, tap to sync, or press Auto-fix.
3. The repair is remembered for that exact video file.

## States every screen needs

Loading (artwork placeholders, no spinners over content), empty (one sentence and one action), offline (cached content with a small notice), and failed (what broke, plus Retry).

## Non-goals

- Bundled, recommended or auto-discovered sources
- Torrents, debrid services, site scrapers, or extracting streams from embedded web players
- Bypassing DRM, logins, regional limits or anti-hotlinking checks
- Downloads for offline viewing, in the first version
- Multiple profiles, social features
- Live TV and in-app live sports until [milestone 6](roadmap.md#6-live-sports)
- App Store distribution
- tvOS, though nothing in the design should block it
