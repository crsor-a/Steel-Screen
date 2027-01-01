# Roadmap

Each milestone ends with something usable. Dates are left out on purpose. The source, subtitle and account work is broken into steps in [Framework](framework.md#build-order).

## 0. Foundations

- Xcode project, Swift package modules, CI, design tokens
- Database, migrations, registers and merge fixtures
- Provider registry, connections, credential vault and guarded HTTP
- Fixed bundle ID, secret handling and the GPL-3.0 license
- App icon, logging and String Catalog

**Done when** an empty app runs on Mac and a free-signed iPhone, and data survives reinstalling over it.

## 1. Catalog and tracking

- TMDB client and cache
- Top navigation pill, iPhone tab bar and hero carousel
- First launch, Home, Movies, Shows, Search, Library, person, title and season pages
- Watchlist, ratings, private notes, manual watched state
- Where to watch, with attribution
- Online Ratings
- JSON export and import

**Done when** it is a good movie tracker with no playback, including offline.

## 2. Jellyfin and the player

- Engine trial first; confirm or replace AetherEngine
- Jellyfin connection, library index, background checks and version choice
- Player, tracks, progress, Continue Watching
- Skip buttons and Next Episode

**Done when** a full season plays through with correct progress in both apps.

## 3. Captions and custom sources

- OpenSubtitles and local files
- Caption Repair levels 1 and 2
- Custom API mapping
- TheIntroDB and manual markers

**Done when** caption targets in [Testing](testing.md#caption-fixtures) pass and an invented JSON API plays without code changes.

## 4. Sync and web

- Server, device pairing and change exchange
- Optional encrypted secret sync
- Web catalog, tracking and Jellyfin playback

**Done when** every [acceptance check](testing.md#acceptance-checks) passes across Mac, iPhone and browser.

## 5. Taste and polish

- Taste engine, Top Picks, reasons and Your Taste
- Caption consensus
- Emby
- Final accessibility and performance passes; both are also checked in every milestone

**Done when** every recommendation shows a true reason and every [speed target](quality.md#speed) is met.

## 6. Sports

Set aside. Start only if it is wanted later, and decide then where it lives without adding a sixth tab.

- Schedules, followed teams and links
- Jellyfin Live TV: channels and guide from your own tuner
- Live playback: join at the live edge, pause, rewind within the buffer, Go Live
- Match games to guide entries by teams, league and start time; ask when unsure
- Play on game pages when a connected channel carries the game
- Live scores, if the chosen data plan includes them

**Done when** a followed team's game opens, plays live, and survives a pause and a brief network drop.

## Later, if wanted

iCloud sync, Trakt import, Plex, downloads from Jellyfin, tvOS, widgets.

## Main risks

| Risk | Response |
|---|---|
| Player engine falls short | Trial in milestone 2; keep the engine replaceable |
| Episode numbers disagree | Mapping table and manual correction from the start |
| Seven-day signing is tiresome | Reliable export and early sync; paid membership remains an option |
| API terms or limits change | Separate adapters, cached data, recheck before each milestone |
| Scope | Finish each milestone before starting the next |
