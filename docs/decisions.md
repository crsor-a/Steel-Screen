# Decisions

Status is **accepted** unless noted. To change one, add a new entry that replaces it.

## 1. TMDB IDs are canonical
Catalog and personal data need one identity. TMDB covers both films and shows. **Cost:** some services prefer TVDB, and episode order can differ, so external IDs and mappings are stored too.

## 2. Local database first
The interface reads only local state. **Why:** speed, offline use and no dependence on a server. **Cost:** merge logic.

## 3. Native Swift apps and a separate web app
**Why:** the app must feel native, and the web should not imitate it. **Cost:** some rules are written twice and held together by shared fixtures.

## 4. SQLite rather than SwiftData
**Why:** explicit migrations, queries and transactions shared with synced registers. GRDB is the intended library.

## 5. AetherEngine beside AVPlayer
**Status:** provisional until the milestone 2 trial. **Why:** it covers iOS and macOS, handles MKV and complex subtitles, and leaves the interface to us. **Alternatives:** KSPlayer defaults to GPL, with several features in a paid edition. MPVKit describes itself as unsuitable for production. **Cost:** AetherEngine is young and requires a recent toolchain.

## 6. Describe custom APIs; do not run plug-ins
**Why:** a JSON mapping is inspectable, portable and cannot run code. **Cost:** unusual APIs need a small adapter service you write yourself.

## 7. No add-on marketplaces, scrapers or embedded players
An earlier idea included Stremio-style add-ons; it was dropped. **Why:** Steel Screen is a client for servers you control or may use, not a way to find streams. Embedded players also prevent reliable progress, captions and skipping.

## 8. Self-hosted sync before iCloud
**Why:** development uses a free Apple account, and the web app needs a server anyway. The provider interface leaves room for iCloud.

## 9. Registers rather than an operation log
Replaces an earlier log design. **Why:** one merge rule, safe repeats, offline changes, and no compaction or snapshots. **Cost:** intermediate values are not kept, which nothing needs.

## 10. Most recent position wins
**Why:** choosing the furthest position breaks rewatching.

## 11. Use alass-core for alignment
**Why:** it already handles offsets, splits and different languages. **Cost:** GPL-3.0 obligations in a public repository. **Fallback:** write a simpler aligner informed by ffsubsync, which is MIT licensed.

## 12. Arithmetic recommendations
**Why:** explainable, private, works from few ratings, and avoids TMDB's restrictions on AI and machine learning.

## 13. iOS 26 and macOS 26 minimum
**Why:** one user with current devices; no compatibility layer for materials. Revisit if a device cannot update.

## 14. Top navigation pill on Mac and iPad
Replaces an earlier sidebar plan. **Why:** artwork gets the full window, following Apple's Games app, but without its dark strip behind the navigation. **Cost:** room for only a few sections, so sources move to the profile menu and Watchlist into Library. The web keeps its sidebar.

## 15. Five sections
Home, Movies, Shows, Library and Search, in that order everywhere. Sports was planned as a sixth and set aside. **Why:** six icons crowded the bar, and five fit the system tab bar. **Cost:** sports would need another home if it returns.

## 16. Personal distribution
**Why:** built and installed by its user. Nothing is designed around App Store review.

## 17. Always dark
Replaces the earlier light theme. **Why:** artwork and video sit best on near-black, and one appearance can be tuned precisely. **Cost:** no light option.

## 18. Ten rows at most on Home
**Why:** a short, well-chosen page is easier to use than an endless one. Continue Watching absorbs Up Next. **Cost:** some rows rotate daily.

## 19. GPL-3.0 for the repository
**Why:** the repository is public and alignment uses GPL code. Add the license with the first code. **Alternative:** a private repository with no shared builds.

## 20. Keys at the moment of need
**Why:** only TMDB is required to start. Asking for seven keys at launch would ruin the first minute.

## 21. Deep settings behind a short first page
Replaces an earlier plan for few settings. **Why:** the owner wants the range other open-source players offer. Strong defaults, search and More Options keep it calm. **Cost:** more combinations to test, so only engine-supported options appear.

## 22. Plain Go and SQLite rather than PocketBase
**Why:** sync, device sign-in and the gateway are all custom here, so PocketBase would mostly add an unfinished dependency to work around. **Cost:** sign-in code is ours to write and test.

## 23. Menus instead of bubbles
**Why:** rows of capsules for filters and rating sites looked busy. One menu is quieter and more native. **Cost:** one extra tap to change a choice.

## 24. Separate player islands and a thick scrubber
**Why:** playback and options are different jobs, and a plain white-on-gray bar reads at a glance. **Cost:** chapters are no longer shown on the bar.
