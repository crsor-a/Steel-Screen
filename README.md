# Steel Screen

A minimal, native-feeling media app for macOS and iOS, with a companion web version. It browses movies and shows through TMDB, tracks what you watch, and plays from media sources you connect.

**Status:** design stage. This repository holds documentation only; no app code exists yet.

## What it does

- Apple TV-style home with a hero carousel, Continue Watching, Top 10s and recommendation rows
- Title pages showing where something streams, with links out to those services
- In-app playback from Jellyfin, Emby or a JSON API you describe
- Live progress, watched state and episode tracking
- Watchlist and 1–5 star ratings that drive explainable, on-device recommendations
- Subtitles with **Caption Repair**: nudge, auto-align, and outlier detection
- Skip Intro, Skip Recap, Skip Credits and Next Episode
- Sync through a small server you host

The app ships with no sources. It plays media you have the right to access.

## Documentation

| Document | Covers |
|---|---|
| [Product](docs/product.md) | Scope, screens, flows, non-goals |
| [Architecture](docs/architecture.md) | Layers, modules, repository layout, core protocols |
| [Data model](docs/data-model.md) | Identity, tables, synced registers |
| [Catalog](docs/catalog.md) | TMDB, home rows, caching, where to watch |
| [Framework](docs/framework.md) | Source, subtitle and account engineering |
| [Sources](docs/sources.md) | Jellyfin, Emby, custom APIs, import utility |
| [Screens](docs/screens.md) | First launch, Movies, Shows, Search, Library, Settings |
| [Layouts](docs/layouts.md) | How every screen looks |
| [Mockups](docs/mockups/README.md) | Pictures of the main screens |
| [Settings](docs/settings.md) | Every option and default |
| [Title page](docs/title-page.md) | Movie and show page layout |
| [Ratings](docs/ratings.md) | Your stars and notes, online scores and reviews |
| [Sports](docs/sports.md) | Set aside for now; kept for later |
| [Player](docs/player.md) | Engines, progress, skip markers, next episode |
| [Captions](docs/captions.md) | Subtitle providers and Caption Repair |
| [Recommendations](docs/recommendations.md) | Ratings, taste profile, ranking |
| [Sync](docs/sync.md) | Accounts, merge rules, credentials |
| [Server and web](docs/server-and-web.md) | Self-hosted server, browser client |
| [Design](docs/design.md) | Visual language on Apple platforms and web |
| [Brand](docs/brand.md) | Character, icon, type, motion, voice |
| [Quality](docs/quality.md) | Speed, privacy, diagnostics, languages |
| [Setup](docs/setup.md) | Toolchain, free-account signing, secrets |
| [Testing](docs/testing.md) | Strategy, fixtures, acceptance checks |
| [Roadmap](docs/roadmap.md) | Milestones and exit criteria |
| [Decisions](docs/decisions.md) | What was chosen and why |
| [Research](docs/research.md) | Verified API facts, open questions, links |

New here? Read Product, then Architecture, then Roadmap.

## Attribution

This product uses the TMDB API but is not endorsed or certified by TMDB. Watch-provider data comes from JustWatch. Both credits must also appear in the app.
