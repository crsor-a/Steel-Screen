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
server/             Go server with SQLite
spec/               Shared JSON Schemas, design tokens, test fixtures
docs/
```

## Swift modules

| Module | Owns | May depend on |
|---|---|---|
| `SteelModel` | Value types, IDs, registers, merge | nothing |
| `SteelStore` | SQLite, migrations, queries | Model |
| `SteelCatalog` | TMDB client, row building, caching | Model, Store |
| `SteelSources` | Source adapters, resolver, leases, progress outbox | Model, Store, Connect |
| `SteelPlayer` | Engine interface, session, progress, segments | Model, Store, Sources |
| `SteelCaptions` | Providers, parsing, Caption Repair | Model, Store, Connect |
| `SteelTaste` | Profile and ranking | Model, Store |
| `SteelConnect` | Provider registry, connections, credential vault, guarded HTTP | Model, Store |
| `SteelSync` | Account link, exchange, encryption | Model, Store |
| `SteelUI` | Tokens and shared components | Model |

Platform targets hold navigation and window code only.

## Core protocols

Illustrative signatures; names may shift during implementation.

```swift
protocol SourceConnector: Sendable {
    func test() async throws -> SourceHealth
    func find(_ item: MediaRef) async throws -> [PlayableVersion]
    func open(_ version: PlayableVersion, at position: Duration) async throws -> PlaybackAsset
}

protocol PlaybackEngine: AnyObject {
    var state: AsyncStream<EngineState> { get }
    func load(_ asset: PlaybackAsset) async throws
    func play()
    func pause()
    func seek(to position: Duration) async
    func select(audio: TrackID?, subtitle: TrackID?) async
}
```

Optional source abilities, subtitle providers and account providers each have their own protocols in [Framework](framework.md).

The UI hides what a source cannot do and never branches on source type.

## Concurrency

- Swift 6 language mode with strict checking.
- Each adapter and the sync engine is an actor.
- Source lookups run in parallel with a four-second limit each. Slow sources appear late; they never block Play.
- Leaving a screen cancels its work.

## Shared logic

Only caption alignment is shared code, because it is heavy and must agree everywhere. Merge and taste rules are small, so Swift and TypeScript implement them separately and must pass the same fixtures in `spec/`.

## Errors

Adapters translate failures into a small shared set: `unreachable`, `unauthorized`, `notFound`, `unsupportedFormat`, `rateLimited(retryAfter)`, `invalidResponse(detail)`. Each maps to one plain sentence and one recovery action.
