# Server and web

One small self-hosted program stores your data and serves the browser app.

## Server

Plain Go with SQLite, in one process. Its storage, sign-in and packages are described in [Framework](framework.md#part-4-accounts).

### Responsibilities

- Sign-in for a single owner; registration closes after setup
- Store and exchange [synced changes](sync.md)
- Hold service keys and make catalog, ratings, subtitle, segment and sports requests for the browser
- Relay Jellyfin requests when the browser cannot connect directly
- Serve the web app

It does not index, store, download or convert video. Jellyfin handles conversion.

### API

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/v1/info` | Server name, versions, generation and features |
| `POST` | `/v1/setup` | Create the owner, once |
| `POST` / `DELETE` | `/v1/session` | Sign in or out |
| `POST` | `/v1/pairings` | Create, claim or approve a pairing code |
| `GET` / `DELETE` | `/v1/devices`, `/v1/devices/{id}` | List or revoke |
| `POST` | `/v1/changes` | Push changes |
| `GET` | `/v1/changes?after={cursor}&limit=500` | Pull changes |
| `GET` | `/v1/events` | New-data signal |
| `GET` | `/v1/catalog/*` | Allowed TMDB requests |
| `GET` | `/v1/ratings/{mediaKey}` | Online scores |
| `GET` | `/v1/reviews/{mediaKey}?site=&page=` | Reviews from one or all sites |
| `GET` | `/v1/watch-links/{mediaKey}` | Service links |
| `GET` | `/v1/segments/{mediaKey}?duration_ms=` | Skip markers |
| `GET` | `/v1/subtitles/search` | Subtitle candidates |
| `POST` | `/v1/subtitles/{id}/download` | One subtitle; spends quota |
| `GET` | `/v1/sports/*` | Allowed sports requests |
| `GET` | `/v1/tint/{imageId}` | Tiny image and colors for [mica](design.md#mica) |
| `GET` | `/v1/services` | Which integrations are set up, with remaining use; never the keys |
| `POST` | `/v1/relay-tickets` | Exchange a Jellyfin token for a [ticket](framework.md#relay-tickets) |
| `GET` / `POST` | `/v1/relay/{sourceId}/*` | Relay to a registered Jellyfin server |
| `GET` | `/healthz` | Health |

These routes cache with the same lifetimes as the apps, use fixed upstream hosts, and limit requests per session. An integration without a key returns "not configured", and the web app hides that feature. The Apple apps may use the same routes, so each key needs entering only once.

### Relay safety

- Reaches only the exact origins saved as Jellyfin sources, never an address taken from a request.
- Refuses redirects to other origins.
- Passes an allowlist of paths and headers, including byte ranges.
- Requires a signed-in session and streams without storing.
- Custom APIs are not relayed. In the browser they work only if they use HTTPS and permit cross-origin requests.

### Running it

One container with one data volume, configured by environment variables:

| Variable | Purpose |
|---|---|
| `STEEL_PUBLIC_URL` | Address used by clients |
| `STEEL_DATA_DIR` | Database location |
| `STEEL_TMDB_TOKEN` | TMDB read token; required |
| `STEEL_MDBLIST_KEY`, `STEEL_OMDB_KEY`, `STEEL_TRAKT_ID` | Ratings and reviews |
| `STEEL_OPENSUBTITLES_KEY` | Subtitles |
| `STEEL_THEINTRODB_KEY` | Skip markers |
| `STEEL_WATCHMODE_KEY` | Service links |
| `STEEL_SPORTSDB_KEY` | Sports |

Keep it private on a home network or a VPN such as Tailscale, with HTTPS. Without HTTPS, browsers disable features the web app needs. Back up with SQLite's online backup, not by copying a live file.

## Web app

TypeScript, React and Vite, installable as a PWA. It follows the [web design](design.md#web), not a copy of the Apple interface.

- IndexedDB holds recent state and unsent changes, so short disconnections are safe.
- Shared JSON Schemas generate the TypeScript types.
- The session is a secure, HTTP-only, same-site cookie. Service keys never reach the browser.

### Playback

The player follows the same [layout](player.md#interface), using a solid translucent surface instead of Liquid Glass.

Browsers cannot reliably play MKV, HEVC, or many audio and subtitle formats.

1. Detect real support with Media Capabilities.
2. Send Jellyfin a matching device profile.
3. Play directly when possible; otherwise use Jellyfin's HLS output through `hls.js`, or natively in Safari.
4. Render SRT and WebVTT as HTML. Ask Jellyfin to burn in image subtitles.

Caption Repair levels 1 and 2 work in the browser through WebAssembly, using another subtitle as the reference. Analyzing audio there is out of scope.

### Differences from the Apple apps

| Feature | Web |
|---|---|
| Direct MKV playback | No, needs conversion |
| Local library files | No |
| Background sync | Only while open |
| Picture in Picture, media keys | Where the browser allows |
