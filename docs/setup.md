# Setup

No code exists yet. These are the requirements the project will be built to.

## Tools

| Tool | Needed for |
|---|---|
| Mac with Xcode 27 (Swift 6.4) | Apple apps; the toolchain AetherEngine supports |
| Rust | Caption alignment |
| Go | Server |
| Node.js LTS | Web app |
| Jellyfin with a few legal test files | Playback development |

The Apple apps can only be built and run on a Mac. Server, web and Rust work runs anywhere.

## Secrets

**This repository is public.** Never commit keys, tokens, server addresses, personal exports or signing files.

- TMDB, OpenSubtitles, Watchmode, TheIntroDB, MDBList, OMDb and Trakt keys are entered in the app and stored in Keychain.
- The server reads keys from its environment.
- Local build settings such as the team ID go in `apps/apple/Local.xcconfig`, which must be ignored before it is created.

A key that reaches a commit is compromised, even if a later commit removes it. Replace it.

## Signing with a free Apple account

| Limit | Effect |
|---|---|
| Profiles last 7 days | The iPhone app stops opening until reinstalled |
| 3 installed apps per device | Steel Screen uses one |
| 10 app IDs, each lasting 7 days | Keep one fixed bundle ID and no extensions |
| Reduced capabilities | Plan without iCloud or push |

### iPhone

1. Add your Apple account in Xcode → Settings → Accounts.
2. Select your Personal Team and a unique bundle ID.
3. Connect the iPhone and enable Developer Mode when asked.
4. Run from Xcode, then trust the developer profile in iPhone settings if prompted.
5. Run again at least every seven days. Installing over the existing app keeps its data. Deleting the app does not.

An `.ipa` signed this way has the same expiry. Sync or export regularly, since a lost install should not mean lost history.

### Mac

Sign to run locally. A build made and run on the same Mac has no weekly profile, as long as it uses no restricted capabilities.

## Rules that keep free signing workable

- No widgets, extensions, push, associated domains or CloudKit
- No dependence on background refresh
- Test each new entitlement with a Personal Team before building on it

## Licensing

`alass-core` is GPL-3.0. Publishing Steel Screen code that builds on it means offering that combined work under GPL-compatible terms. Since this repository is public, the plan is to add a GPL-3.0 `LICENSE` with the first code. The alternative is a private repository with no shared builds. AetherEngine is LGPL-3.0 with an app-store exception.
