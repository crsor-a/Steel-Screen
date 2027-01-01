# Framework

How sources, subtitles and accounts are built. Behavior and screens are in [Sources](sources.md), [Captions](captions.md), [Sync](sync.md) and [Server and web](server-and-web.md); this document covers the machinery beneath them.

## The whole picture

```mermaid
flowchart LR
  subgraph Shared
    R[Registry] --> C[Connections]
    C --> V[Credential vault]
    C --> H[Guarded HTTP]
  end
  Shared --> S[Source resolver] --> P[Player]
  Shared --> T[Subtitle pipeline] --> P
  Shared --> A[Account link]
  P --> DB[(Registers and tables)]
  DB <--> A
  A <--> Server
  S --> O[Progress outbox]
```

Three rules keep the parts separate:

1. Sources know how to play. They know nothing about watchlists or accounts.
2. Accounts move data. They know nothing about video.
3. Only the local database is shared, so any one part can fail without stopping the others.

## Part 1: Shared foundation

### Providers and connections

A **provider** is code: Jellyfin, OpenSubtitles, Steel Screen Server. A **connection** is one configured use of it: "Home Server". Two Jellyfin servers are one provider and two connections.

```swift
struct ProviderDescriptor: Sendable {
    let kind: String                 // "jellyfin"
    let role: ProviderRole           // .source, .subtitles, .account
    let displayName: String
    let auth: [AuthMethod]           // .none, .apiKey, .bearer, .basic, .password, .quickConnect, .pairing
    let settings: [SettingField]     // generates the settings screen
    let probes: [DetectionProbe]     // used by Paste an Address
}

struct Connection: Identifiable, Sendable {
    let id: UUID
    let kind: String
    var name: String
    var icon: IconRef
    var addresses: [URL]             // remote, and optionally local
    var settings: [String: SettingValue]
    var isEnabled: Bool
    var isFavorite: Bool
    var order: Double                // fractional, so reordering changes one value
}
```

Providers are compiled into the app and listed in one registry. Adding one means adding a module and a registry entry; no screen changes. Nothing downloads code.

### Capabilities are small protocols

Each ability is its own protocol, so no adapter has empty methods.

| Protocol | Adds |
|---|---|
| `SourceConnector` | Test, find and open; the only required one |
| `LibraryListing` | Incremental library index |
| `SpecInspecting` | Video, audio and subtitle specs |
| `ProgressReporting` | Started, progress, stopped, watched |
| `HistoryReading` | Import and follow watched state |
| `SegmentProviding` | Skip markers |
| `SubtitleListing` | Sidecar subtitles for a version |
| `LiveChannels` | Milestone 6 |

The app asks `connection as? SegmentProviding`. It never asks "is this Jellyfin?"

### Connection lifecycle

```mermaid
stateDiagram-v2
  [*] --> Draft
  Draft --> Ready: test passes
  Ready --> NeedsSignIn: 401
  NeedsSignIn --> Ready
  Ready --> Degraded: 3 failures
  Degraded --> Ready: probe succeeds
  Ready --> Disabled: by you
  Disabled --> Ready
```

- A failed address falls back to the next one. The local address wins when both answer.
- While degraded, calls fail at once. One probe runs after 30 seconds, then at doubling intervals up to 10 minutes.
- Removing a connection cancels its work, ends open sessions, deletes its credentials and clears its index. Your watch history stays.

### Credential vault

One interface with two stores: Keychain on Apple devices, and an unlocked in-memory vault on the web.

- Keyed by connection ID. Values are never in the database, logs, exports or crash text.
- Adapters do not receive credentials. They ask for an authorized request, and the HTTP layer adds them.
- A 401 triggers one shared refresh where the provider supports it. Waiting requests then retry once. Otherwise the connection becomes **Needs sign-in**.

### Guarded HTTP

Every provider request goes through one client per connection.

| Concern | Rule |
|---|---|
| Origins | Only the connection's addresses and approved media hosts |
| Credentials | Added only for the connection's own origins |
| Redirects | Followed within allowed origins, at most three; credentials dropped on any origin change |
| Plain HTTP | Private network addresses only |
| Time | 4 s lookup, 15 s library page, 30 s subtitle file |
| Size | 2 MB JSON, 10 MB library page, 5 MB subtitle |
| Retry | Reads only: twice, with jitter. Writes only through an outbox |
| 429 | Honor `Retry-After`; pause that connection, not the app |
| Concurrency | Four requests per connection |
| Identity | Generic app name and version, and a random device ID |

Certificate errors are never ignored. A self-signed server needs its certificate authority trusted in the operating system.

## Part 2: Sources

### From Play to picture

```mermaid
flowchart TD
  A[MediaRef] --> B[Local index]
  B --> C[Find, in parallel]
  C --> D[Inspect specs]
  D --> E[Rank]
  E --> F[Open]
  F --> G{Plays?}
  G -- no --> H[Other engine, transcode, next version]
  H --> F
  G -- yes --> I[Session]
```

**Resolver** owns this path. It returns a stream of updates, so the title page shows each source as it answers.

- Play does not wait for everyone. Once a favorite or the previously used version is confirmed, it starts. Otherwise it takes the best answer after 1.5 seconds.
- Identical lookups share one request. The title page and Play use the same results.
- A match needs the same TMDB ID, or the same mapped external ID. Title and year alone only produce a question: "Is this the same film?"

### What a source returns

```swift
struct PlayableVersion: Sendable {
    let connection: UUID
    let id: String                   // stable within the connection
    let label: String?
    let duration: Duration?
    let size: Int64?
    let specs: VersionSpecs          // each field: value and .verified or .reported
}

struct PlaybackAsset: Sendable {
    let url: URL
    let delivery: Delivery           // .file, .hls
    let timing: Timing               // .onDemand, .live
    let isTranscoded: Bool
    let sidecars: [SubtitleTrack]
    let expiresAt: Date?
    let lease: PlaybackLease         // must be closed
}
```

The **lease** represents what the server is doing for us. Closing it is guaranteed on stop, failure, version change and app exit where possible. At the next launch, unclosed leases are closed first. This is what prevents abandoned transcodes.

If an address expires mid-film, the player opens the same version again at the current position, once. If that fails, normal fallback applies.

### Library index

- First run reads every page; later runs request changes since the last one and do a full comparison weekly.
- Rows gone from a full comparison are removed. An incomplete run never removes anything.
- Runs after a connection is added, at launch if older than six hours, and on pull to refresh.
- Items without a usable ID go to **Needs matching** in the source's settings.

### Progress outbox

Reports go through a small table, not straight to the network.

| Field | Meaning |
|---|---|
| `connection_id`, `session_id` | One row per session |
| `event` | Latest state: playing, paused, stopped |
| `position`, `occurred_at` | Latest values |
| `attempts`, `next_attempt_at` | Backoff |

A newer progress report replaces the waiting one. Stopped and watched events are never replaced by progress. Stale playing events are dropped after two minutes; final ones are kept for 30 days.

### Two-way history without echoes

Sources and account sync can both carry the same news. To stop loops:

1. Only the device where something happened reports it to the source.
2. A change that arrived from sync is never reported to a source.
3. A change read from a source is stored with its origin, and never sent back to that source.
4. Changes read from a source use the source's own time, not the time of reading.
5. If two devices read the same change, both create the same session ID from connection, item and time, so it merges into one.

### Conformance kit

Every source must pass one shared test suite before it is enabled: detection, sign-in failure, missing title, several versions, expired address, seek, lease closing, redirect safety, oversized response and cancellation. `FakeSource` passes it too, and drives UI development without a server.

## Part 3: Subtitles

### Pipeline

```mermaid
flowchart LR
  Q[Query] --> S[Search providers] --> M[Merge and rank] --> D[Download] --> N[Normalize] --> K[(Store)] --> X[Transform] --> V[Render]
  E[Embedded and sidecar tracks] --> M
```

| Stage | Work |
|---|---|
| **Query** | Media IDs, languages, duration, file hash, release name, and whether SDH is wanted |
| **Search** | All providers at once, four seconds each; cached 24 hours |
| **Merge** | Remove duplicates by provider file hash, then by normalized name and size |
| **Rank** | Score below |
| **Download** | Check the quota ledger, then fetch once |
| **Normalize** | Unpack, detect encoding, parse to one model, remove advert lines |
| **Store** | By content hash, so identical files are kept once |
| **Transform** | Apply any saved repair, at display time |
| **Render** | Engine for embedded styled tracks; otherwise the app's own renderer |

### Provider protocol

```swift
protocol SubtitleProvider: Sendable {
    func search(_ query: SubtitleQuery) async throws -> [SubtitleCandidate]
    func download(_ candidate: SubtitleCandidate) async throws -> RawSubtitle
    func quota() async throws -> Quota?
}
```

OpenSubtitles is first. Each later service is another adapter.

A custom subtitle service uses the source mapping format:

```json
{
  "schema": 1,
  "role": "subtitles",
  "name": "My Subtitles",
  "baseURL": "https://subs.example.home",
  "auth": { "type": "api_key", "header": "X-Api-Key" },
  "operations": {
    "search": {
      "method": "GET",
      "path": "/search?tmdb={tmdb_id}&s={season}&e={episode}&lang={language}"
    },
    "download": { "method": "GET", "path": "/files/{subtitle_id}" }
  },
  "results": {
    "items": "$.results[*]",
    "id": "$.id",
    "language": "$.lang",
    "release": "$.release",
    "format": "$.format",
    "hearing_impaired": "$.sdh",
    "file_hash": "$.moviehash"
  }
}
```

### Ranking

| Signal | Points |
|---|---|
| File hash matches | 100 |
| Embedded in this file | 90 |
| Supplied by the source | 70 |
| Preferred language, by position | 40, 30, 20 |
| SDH preference matches | 10 |
| Release name similarity | 0–20 |
| Duration within 1% | 10 |
| Popularity and rating | 0–10 |
| Machine translated | −30 |
| Previously marked wrong for this file | Excluded |

Language is a gate before it is a score: languages you did not choose stay under Show All. The chosen track is remembered per file, and the language choice per show.

### One internal format

Every text format becomes a `CueDocument`: cues with start, end, plain text, simple styling and position, plus the original file. Repair, comparison, search and rendering use only this. ASS keeps its original for the engine, and a repair is applied as a time transform to both.

### Quota ledger

Each connection records its remaining downloads and reset time from responses. When unknown, count locally and assume the lowest documented limit.

- Browsing results never downloads.
- Automatic selection may use one download per title, and stops when three remain.
- Consensus states its cost and cannot start if it would exceed the quota.
- With a server connected, devices share its ledger.

### Repair jobs

Alignment runs as a cancellable background job, one at a time, using an interface of timed spans in and a transform out. Results are keyed by file fingerprint, subtitle hash and algorithm version, so an improved algorithm can offer a better repair without discarding yours.

### Unsafe input

Subtitle files are untrusted. Limit unpacked size to 20 MB and 20 entries, ignore paths inside archives, drop cues beyond 50,000, and render text without interpreting HTML, links or external fonts. The parser has fuzz tests.

## Part 4: Accounts

### Profile first, account second

Your **profile** is the local database. An **account** is an optional link between it and one place that stores a copy. Nothing about the app changes when there is no link.

```swift
protocol AccountProvider: Sendable {
    func info() async throws -> AccountInfo
    func link(using method: LinkMethod) async throws -> AccountSession
    func push(_ changes: [Change]) async throws -> PushResult
    func pull(after cursor: Cursor?) async throws -> ChangePage
    func signals() -> AsyncStream<Void>
    func devices() async throws -> [Device]
    func revoke(_ device: Device.ID) async throws
    func eraseRemote() async throws
}
```

The cursor is opaque, so each provider can keep its place differently.

| Provider | Stores | Live signal | Web app | When |
|---|---|---|---|---|
| None | Nothing | – | – | Now |
| Steel Screen Server | SQLite | Event stream | Yes | Milestone 4 |
| CloudKit | Private database | Push | Limited | Needs paid membership |
| WebDAV | Encrypted files per device | Polling | No | Later |

One link is active at a time. Two at once would double the merge cases and help nobody.

### Everything synced is a register

A register is one named value with the time it was set:

```text
entity        key                    field      value               clock            device
rating        movie:603              stars      5                   1798761600000.0  mac
watchlist     movie:603              saved      true                1798761540000.0  phone
play_session  01JGM…                 state      {position: …}       1798761700000.4  phone
source        8f1c…                  name       "Home Server"       1798700000000.0  mac
source        8f1c…                  deleted    true                1798800000000.0  mac
```

One merge rule covers all of it: **the newest clock wins; equal clocks go to the higher device ID.** The result is the same in any order and however many times a change arrives.

Consequences:

- Each device keeps the same table with an extra `dirty` mark. Dirty rows are the upload queue, so 200 position updates offline become one upload.
- The server needs no knowledge of ratings or sessions. New features sync without a server update.
- A new device pulls from zero. There is no separate snapshot format.
- Deleting is another register. `deleted` on a source is final, because its ID is never reused.
- Play counts, watched state and taste are computed from registers and never synced.

The clock is a hybrid logical clock. It follows real time but never runs backward, and moves past any clock it receives.

### Server protocol

#### Push

```json
{
  "generation": "b7c1",
  "changes": [
    {
      "entity": "rating",
      "key": "movie:603",
      "field": "stars",
      "value": 5,
      "time": 1798761600000,
      "counter": 0
    }
  ]
}
```

Up to 500 changes or 1 MB. The server takes the device from the sign-in, not the request. It applies the batch in one transaction and replies with its time and any rejected items.

#### Pull

`GET /v1/changes?after=<cursor>&limit=500` returns registers changed since the cursor, the next cursor and `has_more`. Applying a page and saving its cursor happen in one local transaction.

#### Safety rules

- Changes more than 10 minutes ahead of the server are refused. The device corrects its clock offset, restamps them and retries.
- **Generation** identifies this copy of the server data. A restore creates a new one. When it differs, or the server is behind the cursor, devices pull from zero and upload everything they hold. The server repairs itself from your devices.
- Unknown entities and fields are stored and returned untouched, so old and new app versions coexist.
- Values are limited to 64 KB.

### Server storage

```sql
CREATE TABLE meta (
  name  TEXT PRIMARY KEY,
  value TEXT NOT NULL
) STRICT;

CREATE TABLE owner (
  id            INTEGER PRIMARY KEY CHECK (id = 1),
  name          TEXT NOT NULL,
  password_hash TEXT NOT NULL,
  created_at    INTEGER NOT NULL
) STRICT;

CREATE TABLE device (
  id           TEXT PRIMARY KEY,
  name         TEXT NOT NULL,
  platform     TEXT NOT NULL,
  token_hash   BLOB NOT NULL UNIQUE,
  created_at   INTEGER NOT NULL,
  last_seen_at INTEGER NOT NULL,
  expires_at   INTEGER NOT NULL,
  revoked_at   INTEGER
) STRICT;

CREATE TABLE pairing (
  code_hash  BLOB PRIMARY KEY,
  created_by TEXT NOT NULL REFERENCES device(id),
  expires_at INTEGER NOT NULL,
  used_at    INTEGER
) STRICT;

CREATE TABLE register (
  entity  TEXT NOT NULL,
  key     TEXT NOT NULL,
  field   TEXT NOT NULL,
  value   TEXT,
  time    INTEGER NOT NULL,
  counter INTEGER NOT NULL,
  device  TEXT NOT NULL,
  seq     INTEGER NOT NULL UNIQUE,
  PRIMARY KEY (entity, key, field)
) STRICT, WITHOUT ROWID;

CREATE TABLE cache (
  provider   TEXT NOT NULL,
  key        TEXT NOT NULL,
  body       BLOB NOT NULL,
  expires_at INTEGER NOT NULL,
  PRIMARY KEY (provider, key)
) STRICT, WITHOUT ROWID;

CREATE TABLE quota (
  provider  TEXT PRIMARY KEY,
  remaining INTEGER,
  resets_at INTEGER
) STRICT;
```

`meta` holds the schema version, generation and last sequence number. Each accepted register takes the next sequence number, so pull is a simple range read. One writer at a time guarantees numbers appear in order.

### Signing in

#### First device

1. Starting the server for the first time prints a one-time setup code to its log.
2. Enter the server address and that code, then choose a name and password.
3. Setup closes permanently. Resetting a lost password requires command access to the server.

#### More devices

1. A signed-in device chooses **Add Device** and shows a QR code and an eight-character code, valid for five minutes and one use.
2. The new device scans or types it and names itself.
3. The first device shows the name, and you approve.

The password also works. Nobody should have to type it on a phone.

#### Tokens

- Each device gets its own random 256-bit token. The server stores only its hash.
- Tokens expire after 180 days without use. Revoking one takes effect at the next request and closes its event stream.
- The browser uses a secure cookie instead, lasting 30 days, and the server checks the request origin.
- Passwords are hashed with Argon2id. Sign-in and pairing allow five failures, then slow down.

Plain random tokens are used rather than signed ones, because immediate revocation matters more than avoiding one database read.

### Linking and moving

On linking, show what each side holds: "This iPhone: 142 ratings. Server: 96." Then choose:

| Choice | Result |
|---|---|
| **Merge** (default) | Newest value wins for each item |
| **Use server's** | This device is replaced, after an automatic export |
| **Use this device's** | The server is replaced, after a server backup |

Moving to another provider links the new one, uploads everything, verifies counts and checksums, then unlinks the old one. The old copy stays until you erase it.

### Secret sync

Off by default. When on:

1. Choose a passphrase. Argon2id derives a key from it on the device.
2. That key encrypts a random **vault key**. Changing the passphrase re-encrypts only the vault key.
3. Each credential is encrypted with the vault key and bound to its connection ID, then stored as an ordinary register.
4. A new device asks for the passphrase once and keeps the vault key in Keychain.

The server sees only encrypted data. Use libsodium on every platform, so results match. On the web, the vault stays unlocked in memory until the tab closes.

#### Relay tickets

The browser sometimes needs the server to reach Jellyfin for it. The browser exchanges its Jellyfin token for a ticket. The server holds that token in memory only, for that source and session, and discards it on sign-out, restart or after four hours. It is never written to disk.

### Inside the server

Plain Go with its standard HTTP server and SQLite, as one program and one file of data.

| Package | Owns |
|---|---|
| `auth` | Setup, sign-in, pairing, tokens, limits |
| `changes` | Push, pull, event stream |
| `gateway` | TMDB, ratings, subtitle, segment and sports requests, cache, quota |
| `relay` | Jellyfin tickets and streaming |
| `web` | Built browser app |
| `store` | SQLite, migrations, backup |

Commands: `steel serve`, `steel backup`, `steel restore`, `steel reset-password`, `steel doctor`.

The server backs itself up nightly and keeps seven copies. Restoring creates a new generation. Doctor checks the address, certificate, clock, disk space and each configured service.

### Threats considered

| Threat | Protection |
|---|---|
| Lost phone | Revoke its token; change source passwords if the device was unlocked |
| Server data stolen | Hashed tokens, encrypted source credentials; history is readable |
| Someone finds the address | Setup closed, attempt limits, private network recommended |
| Malicious source response | Size limits, strict parsing, approved hosts |
| Server used to reach other machines | Fixed gateway hosts; relay limited to saved Jellyfin origins |
| Cross-site request | Same-site cookie and origin check |
| Bad backup | Restore check, then repair from devices |

## Build order

Each step works alone and is tested before the next.

| Step | Delivers | Milestone |
|---|---|---|
| 1 | Registers, clock, merge fixtures | 0 |
| 2 | Registry, connections, vault, guarded HTTP, `FakeSource` | 0 |
| 3 | Resolver, leases, outbox, conformance kit | 2 |
| 4 | Jellyfin: play, then index, specs, progress, history | 2 |
| 5 | Subtitle model, parsers, renderer, local files | 3 |
| 6 | OpenSubtitles, quota ledger, ranking | 3 |
| 7 | Repair jobs | 3 |
| 8 | Custom source and subtitle mappings | 3 |
| 9 | Server: setup, tokens, push, pull | 4 |
| 10 | Apple link, pairing, merge choices | 4 |
| 11 | Gateway, web app, relay tickets | 4 |
| 12 | Secret sync | 4 |

Registers come first even though sync arrives in milestone 4. Everything you save from day one is then ready to sync, with nothing to convert.
