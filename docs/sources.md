# Sources

A source is a server you connect that can play something. Three kinds are planned.

| Kind | Library | Playback | Progress | Skip markers | Subtitles |
|---|---|---|---|---|---|
| Jellyfin | Yes | Direct or transcoded | Two-way | Yes | Yes |
| Emby | Yes | Direct or transcoded | Two-way | To confirm | Yes |
| Custom API | If mapped | Direct HTTP or HLS | If mapped | If mapped | If mapped |

Jellyfin is the reference implementation. Plex is deferred. The machinery behind every source is in [Framework](framework.md#part-2-sources).

## Adding a source

1. **Paste an address.** The app tries HTTPS first, then HTTP for local addresses only.
2. **Detect.** Probe Jellyfin's `/System/Info/Public`, then Emby. If neither matches, offer Custom API.
3. **Sign in.** Jellyfin offers Quick Connect or a password. Passwords are exchanged for a token and discarded.
4. **Test.** Check connection, sign-in, one lookup, one playable asset and seek support. Each check reports separately.
5. **Personalize.** Name, icon (built-in symbol, emoji or image), color and favorite.

Nothing is saved until the connection test passes, unless you choose Save Anyway.

## Source settings

Every source has: enabled, favorite, order, name, icon, address, second address for local use, preferred quality, maximum bitrate, progress reporting, Test and Remove. Adapters add their own.

## Background checks

Opening a title page checks every enabled source at once and lists what each one has.

1. **Show saved results immediately**, marked with their age if over a day old.
2. **Look up** the movie, or for a show the episode Play would open. Each source gets four seconds and reports independently.
3. **Read the specs** from the cheapest place that has them:
   - Jellyfin and Emby: media stream details on the library item
   - Custom API: mapped spec fields
   - HLS: the main playlist's resolution, codec, range, audio and subtitle entries
   - Direct file: the container header, using small byte-range requests
4. **Save** the result and update the page in place.

| Spec | Examples |
|---|---|
| Video | 4K, HEVC, 24 fps |
| Range | SDR, HDR10, HDR10+, Dolby Vision |
| Audio | English Atmos, French 5.1, audio description |
| Subtitles | English SDH, Spanish, forced |
| File | MKV, 18.2 GB, 24 Mbps |
| Playback here | Plays directly, needs conversion, unsupported |

Rules:

- A check never starts playback, a transcode or a progress report.
- Header reads stop at 4 MB per file. If that is not enough, show the specs found so far.
- At most three header reads run at once, for the top five versions. The rest wait until the full list is opened.
- On a metered or Low Data Mode connection, skip header reads and use reported specs only.
- Leaving the page cancels unfinished checks.
- Specs are **verified** when read from the stream or server analysis and **reported** when an API merely claims them. A name such as "Movie.2160p.mkv" is a hint and never earns a badge.
- Results stay fresh for 24 hours. Pull to refresh checks again. A playback failure clears that version's result.
- Opening an episode, or changing season, checks it then. Do not check a whole series at once.

## Choosing a version

Among available versions, sort by:

1. Same source and version as the current session or previous episode
2. Favorite source
3. Plays directly on this device
4. Preferred resolution and audio language
5. Source order

The source menu shows why a version was chosen, for example "Favorite · plays directly".

## Jellyfin

| Need | Endpoint |
|---|---|
| Detect | `GET /System/Info/Public` |
| Password sign-in | `POST /Users/AuthenticateByName` |
| Quick Connect | `POST /QuickConnect/Initiate`, poll `GET /QuickConnect/Connect`, then `POST /Users/AuthenticateWithQuickConnect` |
| Library | `GET /Items` with provider IDs included |
| Episodes | `GET /Shows/{seriesId}/Episodes` |
| Playback options | `POST /Items/{itemId}/PlaybackInfo` with a device profile in the body |
| Started | `POST /Sessions/Playing` |
| Progress | `POST /Sessions/Playing/Progress` |
| Stopped | `POST /Sessions/Playing/Stopped` |
| Mark watched / unwatched | `POST` / `DELETE /UserPlayedItems/{itemId}` |
| Skip markers | `GET /MediaSegments/{itemId}` |
| Subtitles | `GET /Videos/{itemId}/{mediaSourceId}/Subtitles/{index}/Stream.{format}` |

Notes:

- Jellyfin filters on whether an item *has* a TMDB ID, not on a particular ID. Build a local `source_item` index from the library and refresh it incrementally.
- Positions are ticks: 10,000 per millisecond. Convert only inside the adapter.
- Send playback options in the body. The equivalent query parameters are obsolete.
- Always send Stopped, even after an error, so the server ends any transcode.
- Segment types are Intro, Outro, Recap, Preview, Commercial and Unknown. The server stores them, but a plugin must create them.
- On first connect, offer to import watched history. Afterwards the newest change wins.

## Emby

Jellyfin began as an Emby fork, so the adapters share structure but not code. Confirm every endpoint against a real Emby server before writing this adapter.

## Custom API

For a JSON API you run or are allowed to use. You describe its responses; no code is downloaded or run.

### Setup

1. Enter the base URL and sign-in method: none, bearer token, API-key header or basic.
2. Or import an OpenAPI file to pre-fill available paths.
3. Enter a sample title and run the lookup.
4. The real response appears beside the app's fields. Pick a value for each field; a live preview shows the result.
5. Test playback and save. Definitions can be exported without secrets.

### Definition

```json
{
  "schema": 1,
  "name": "Home Archive",
  "baseURL": "https://media.example.home",
  "auth": { "type": "bearer" },
  "operations": {
    "movie": {
      "method": "GET",
      "path": "/library/movie/{tmdb_id}"
    },
    "episode": {
      "method": "GET",
      "path": "/library/show/{tmdb_id}/{season}/{episode}"
    },
    "progress": {
      "method": "POST",
      "path": "/progress/{version_id}",
      "body": { "position": "{position_ms}", "state": "{state}" }
    },
    "library": {
      "method": "GET",
      "path": "/library?page={page}"
    },
    "segments": {
      "method": "GET",
      "path": "/files/{version_id}/markers"
    }
  },
  "library": {
    "items": "$.items[*]",
    "id": "$.id",
    "type": "$.kind",
    "type_values": { "movie": "film", "show": "series" },
    "tmdb_id": "$.ids.tmdb",
    "updated_at": "$.changed",
    "next_page": "$.next"
  },
  "segments": {
    "items": "$.markers[*]",
    "kind": "$.type",
    "kind_values": { "intro": "opening", "credits": "ending" },
    "start_ms": "$.start",
    "end_ms": "$.end"
  },
  "versions": {
    "items": "$.files[*]",
    "id": "$.id",
    "url": "$.url",
    "label": "$.quality",
    "container": "$.container",
    "duration_ms": "$.duration_ms",
    "size_bytes": "$.size",
    "specs": {
      "height": "$.video.height",
      "video_codec": "$.video.codec",
      "range": "$.video.hdr",
      "audio": "$.audio[*].label"
    },
    "subtitles": {
      "items": "$.subtitles[*]",
      "url": "$.url",
      "language": "$.lang"
    }
  }
}
```

Available variables: `tmdb_id`, `imdb_id`, `tvdb_id`, `season`, `episode`, `version_id`, `position_ms`, `duration_ms`, `state`, `page`.

Only `movie` or `episode` and `versions` are required. The others switch on features: `library` fills New in Your Sources and Library, `segments` supplies skip buttons, and `progress` reports your position. `*_values` translate the API's words into the app's. Library reading stops when `next_page` is missing or repeats, or after 500 pages. Times are milliseconds unless the definition sets `"time_unit": "seconds"`.

Paths support a small JSONPath subset: names, indexes and `[*]`. No scripts, filters or expressions. Values are URL-encoded before insertion.

### Limits

- Responses must be JSON, up to 2 MB, and name a direct HTTP(S) media file or HLS playlist.
- HTML pages, embedded players, torrents and resolver services are unsupported.
- The only configurable header is the sign-in header. `Referer`, `Origin` and `User-Agent` cannot be overridden.
- Credentials go only to the base URL's origin. Additional media hosts must be approved by name, and never receive the credentials.
- Redirects to another origin drop sign-in headers.

## Health

Check a source when it is added, at launch if it has not responded that day, and after a playback failure. Three consecutive failures mark it **Unavailable** and move it last. It is never disabled automatically.
