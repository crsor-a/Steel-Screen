# Steel Screen

Personal media app for macOS and iOS (SwiftUI), with a companion web version. Design stage: no app code yet.

## Read first

`docs/product.md`, `docs/architecture.md`, `docs/roadmap.md`, `docs/decisions.md`. For UI work, also `docs/design.md` and the pictures in `docs/mockups/`. Where a mockup and a text sketch differ, the mockup wins.

## Design

- Minimal, Apple-adjacent, always dark. Five sections: Home, Movies, Shows, Library, Search. Sports is set aside.
- Use real SF Symbols and system fonts in the Apple apps. The mockup icons and Inter text are stand-ins. SF Symbols are not licensed for the web; use Lucide there.
- Choices use native menus, never rows of bubbles.
- Player controls are separate glass islands. The scrubber stands alone: one thick bar, white for played, gray for the rest, no knob.

## Sources

- Jellyfin, Emby and the Custom API in `docs/sources.md`. The app ships with no sources.
- Custom API takes JSON that names a direct media file or HLS playlist. No embedded players, stream extraction, torrents, debrid or `Referer`/`Origin`/`User-Agent` overrides.

## Working rules

- This repository is public. Never commit keys, tokens, server addresses, personal exports or signing files.
- Signing is a free Apple account: no extensions, push, CloudKit or other restricted capabilities. See `docs/setup.md`.
- Follow the repository layout in `docs/architecture.md`.
- Update the matching document when a decision changes.
