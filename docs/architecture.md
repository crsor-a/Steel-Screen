# Architecture

## Shape

```mermaid
flowchart TD
  UI[SwiftUI apps] --> Features
  Features --> Store[(Local database)]
  Features --> Catalog[Catalog: TMDB]
  Features --> Sources[Source adapters]
  Features --> Player[Player core]
  Features --> Captions[Caption engine]
  Features --> Taste[Taste engine]
  Player --> Sources
  Player --> Captions
  Player --> Store
  Taste --> Store
  Store <--> Sync[Sync provider]
  Sync <--> Server[Steel Screen Server]
  Web[Web app] --> Server
```

The database is the single source of truth for the UI. Network layers write into it and views observe it. A view never waits on a server to show known state.

## Repository layout

```text
apps/
  apple/            Xcode project: iOS and macOS targets
  web/              TypeScript and React client
packages/
  SteelKit/         Swift package, one target per module
  captions-core/    Rust: alignment, C ABI for Swift, WASM for web
server/             Go server built on PocketBase
spec/               Shared JSON Schemas, design tokens, test fixtures
docs/
```

## Swift modules

| Module | Owns | May depend on |
|---|---|---|
| `SteelModel` | Value types, IDs, operations | nothing |
| `SteelStore` | SQLite, migrations, queries | Model |
| `SteelCatalog` | TMDB client, row building, caching | Model, Store |
| `SteelSources` | Adapters, URL detection, source ranking | Model, Store |
| `SteelPlayer` | Engine interface, session, progress, segments | Model, Store, Sources |
| `SteelCaptions` | Providers, parsing, Caption Repair | Model, Store |
| `SteelTaste` | Profile and ranking | Model, Store |
| `SteelSync` | Operation exchange, merge, encryption | Model, Store |
| `SteelUI` | Tokens and shared components | Model |

Platform targets hold navigation and window code only.

## Core protocols

Illustrative signatures; names may shift during implementation.

```swift
protocol MediaSource: Sendable {
    var id: SourceID { get }
    var capabilities: SourceCapabilities { get }

    func test() async throws -> SourceHealth
    func find(_ item: MediaRef) async throws -> [PlayableVersion]
    func inspect(_ version: PlayableVersion) async throws -> VersionSpecs
    func open(_ version: PlayableVersion, at position: Duration) async throws -> PlaybackAsset
    func segments(for version: PlayableVersion) async throws -> [Segment]
    func report(_ event: PlaybackEvent) async throws
}

protocol PlaybackEngine: AnyObject {
    var state: AsyncStream<EngineState> { get }
    func load(_ asset: PlaybackAsset) async throws
    func play()
    func pause()
    func seek(to position: Duration) async
    func select(audio: TrackID?, subtitle: TrackID?) async
}

protocol SubtitleProvider: Sendable {
    func search(_ query: SubtitleQuery) async throws -> [SubtitleCandidate]
    func download(_ candidate: SubtitleCandidate) async throws -> SubtitleFile
}

protocol SyncProvider: Sendable {
    func push(_ operations: [Operation]) async throws
    func pull(after cursor: SyncCursor?) async throws -> SyncPage
}
```

Adapters declare capabilities such as `progressWrite`, `segments`, `subtitles` and `transcoding`. The UI hides what a source cannot do and never branches on source type.

## Concurrency

- Swift 6 language mode with strict checking.
- Each adapter and the sync engine is an actor.
- Source lookups run in parallel with a four-second limit each. Slow sources appear late; they never block Play.
- Leaving a screen cancels its work.

## Shared logic

Only caption alignment is shared code, because it is heavy and must agree everywhere. Merge and taste rules are small, so Swift and TypeScript implement them separately and must pass the same fixtures in `spec/`.

## Errors

Adapters translate failures into a small shared set: `unreachable`, `unauthorized`, `notFound`, `unsupportedFormat`, `rateLimited(retryAfter)`, `invalidResponse(detail)`. Each maps to one plain sentence and one recovery action.
