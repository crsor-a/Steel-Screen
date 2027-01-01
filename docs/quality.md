# Quality

Sleek is mostly speed and steadiness. These are requirements, not hopes.

## Speed

Measured on the oldest supported device in use, with a warm cache unless noted.

| Moment | Target |
|---|---|
| Launch to usable Home | 1.0 s |
| First launch after setup | 2.5 s |
| Poster tap to title page | Next frame; the artwork is already there |
| Title page text, not cached | 800 ms |
| Play to first frame, local network | 1.5 s |
| Play to first frame, remote | 3.0 s |
| Seek, local network | 700 ms |
| Scrolling | No dropped frames at the display's refresh rate |
| Search result after typing stops | 500 ms |
| Memory while browsing | Under 350 MB |

- Decode and downsize images off the main thread, to the size shown.
- Load artwork for the next two cards in each row, and nothing further.
- Animate only position, scale and opacity. Blur artwork once and reuse it.
- Extract artwork colors once per title and store them.
- Fail CI when launch or scrolling benchmarks slow by more than 10%.

## Battery and data

- Hardware decoding whenever the format allows. Playback details says when it does not.
- No polling in the background. Live scores refresh only while visible.
- Low Power Mode pauses hero movement and background checks.
- Low Data Mode uses smaller artwork and reported specs.

## Offline

Home, Library, opened title pages, notes and ratings all work. Changes queue and send later. Unavailable actions dim with a reason rather than disappearing. One small cloud symbol beside the profile circle shows the state.

## Privacy

- No analytics, crash service, advertising or tracking.
- Outgoing requests go only to services you configured, TMDB, and image hosts they name.
- Identifying headers use a generic app name and version, never yours.
- Notes, ratings and history go only to your own server.

## Diagnostics

Use the system log with separate categories for catalog, sources, player, captions and sync. Mark addresses, titles and account names as private, and never log tokens.

**About → Diagnostics** keeps the last seven days on the device: failures, playback sessions with engine and startup time, and sync results. Export produces a text file with tokens, addresses and titles removed, shown in full before sharing.

## Language

- English at launch, with every string in a String Catalog from the first screen.
- Catalog content follows your chosen language separately from the interface.
- Layouts allow 40% longer text and mirror for right-to-left languages. Playback controls and the scrubber do not mirror.
- Dates, numbers, runtimes and content ratings follow the region.

## Data safety

- Back up the database before every migration and keep the last three copies.
- A failed migration restores the backup and says so.
- Export weekly to a folder you choose, off by default but suggested once, since [free signing](setup.md#signing-with-a-free-apple-account) makes losing an install more likely.
- Import shows what will change before changing it.
