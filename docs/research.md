# Research

Checked 1 January 2027. Recheck terms and limits before building each integration.

**Confidence:** *Source* means read in the project's own code or documentation. *Search* means taken from search summaries because the page could not be opened directly.

## Findings

| Topic | Finding | Confidence |
|---|---|---|
| TMDB | Free for non-commercial use with attribution | Search |
| TMDB | Content may not be cached for more than six months | Search |
| TMDB | Terms restrict use with AI and ML applications | Search |
| TMDB | `append_to_response` allows 20 items | Search |
| TMDB | Rate limit reported by staff in 2024 as about 40–50 requests per second | Search |
| TMDB | Provider results omit direct links and require JustWatch credit | Search |
| Watchmode | Free tier: non-commercial, attribution, 30-day cache; app links are paid, web links separate | Search |
| Jellyfin | Endpoints, segment types and progress fields in [Sources](sources.md#jellyfin) | Source |
| Jellyfin | `/Items` filters by presence of a TMDB ID | Source |
| Jellyfin | Segments need a plugin to create them | Search |
| TheIntroDB | v4 `GET /media`; TVDB, then TMDB, then IMDb; optional bearer key | Source |
| TheIntroDB | Its Jellyfin plugin needs Jellyfin 12, or an older release for 10.11.6+ | Source |
| OpenSubtitles | 5 downloads a day without an account, 20 with a free one; reports conflict | Search |
| AetherEngine | LGPL-3.0 with app-store exception; iOS 17.4, macOS 14.4, Xcode 27 | Source |
| KSPlayer | GPL by default; paid LGPL edition | Source |
| MPVKit | Calls itself suitable only for learning | Source |
| alass | GPL-3.0; handles offsets, splits and frame rates | Source |
| ffsubsync | MIT; global offset and frame rate | Source |
| PocketBase | SQLite, sign-in, realtime; before 1.0; official JavaScript and Dart clients, no Swift | Source |
| MDBList | Scores from IMDb, Rotten Tomatoes, Metacritic, Letterboxd and Trakt; free tier reported as 1,000 requests a day | Search |
| OMDb | IMDb, Rotten Tomatoes and Metacritic scores; 1,000 free requests a day | Search |
| Trakt | Comments endpoint for movies and shows, sortable by likes or date | Search |
| Letterboxd | API access excludes personal projects | Search |
| TheSportsDB | Free tier about 30 requests a minute, non-commercial; live scores paid; price reports conflict | Search |
| SwiftUI | iPhone tab bars move tabs past the limit into More | Search |
| CloudKit JS | Session lasts 30 minutes, or two weeks if kept signed in | Search |
| Apple free account | 7-day profiles, 3 apps per device, 10 app IDs | Search |

Jellyfin details were read from its development branch. Check them against the version you run.

## Open questions

1. What exactly do TMDB's AI terms cover? The planned scoring avoids the question.
2. Do OpenSubtitles' exact search parameter names and quota fields match expectations? Read the official reference.
3. What are TheIntroDB's v4 response format and rate limits?
4. Does a Personal Team permit every entitlement listed in [Player](player.md#platform-notes)?
5. Does Emby expose skip markers to third-party apps?
6. Does AetherEngine handle the [media matrix](testing.md#media-matrix) reliably on real devices?
7. How do Watchmode's free web links behave when opened on iOS?
8. Which leagues, broadcaster details and limits does TheSportsDB's free tier include?
9. Does MDBList accept TMDB IDs, return rating counts, and permit this use?
10. Which rating and spoiler fields do TMDB reviews and Trakt comments include?
11. Does the iPhone system tab bar show all six sections when Search has its dedicated role?

## Links

- TMDB: [terms](https://www.themoviedb.org/api-terms-of-use), [FAQ](https://developer.themoviedb.org/docs/faq), [watch providers](https://developer.themoviedb.org/reference/tv-series-watch-providers), [rate limits](https://developer.themoviedb.org/docs/rate-limiting)
- Watchmode: [documentation](https://api.watchmode.com/docs), [terms](https://api.watchmode.com/tc)
- Jellyfin: [source](https://github.com/jellyfin/jellyfin), [API reference](https://api.jellyfin.org), [media segments](https://jellyfin.org/docs/general/server/metadata/media-segments)
- TheIntroDB: [Jellyfin plugin](https://github.com/TheIntroDB/jellyfin-plugin)
- OpenSubtitles: [about the API](https://opensubtitles.tawk.help/article/about-the-api)
- Playback: [AetherEngine](https://github.com/superuser404notfound/AetherEngine), [KSPlayer](https://github.com/kingslay/KSPlayer), [MPVKit](https://github.com/mpvkit/MPVKit)
- Alignment: [alass](https://github.com/kaegi/alass), [ffsubsync](https://github.com/smacke/ffsubsync)
- Server: [PocketBase](https://pocketbase.io/docs)
- Apple: [membership comparison](https://developer.apple.com/support/compare-memberships/), [CloudKit JS sign-in](https://developer.apple.com/documentation/cloudkitjs/cloudkit.container/setupauth)
