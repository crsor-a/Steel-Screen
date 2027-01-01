# Screens

Every screen not covered by its own document. Home is in [Design](design.md#home-rows), and the others are [Title page](title-page.md), [Ratings](ratings.md), [Player](player.md#interface) and [Sports](sports.md).

## First launch

Four steps, each one idea on a full-screen backdrop. Under a minute, and everything after the first is skippable.

1. **Connect the catalog.** One field for a TMDB token, a link to get one, and a live check. This is the only requirement. Someone with a Steel Screen Server signs in instead, and it supplies the rest.
2. **Your services.** A grid of service icons for your region. Tap the ones you pay for.
3. **Add a source.** Paste an address, or Later.
4. **A few favorites.** Rate any of 12 posters, or Skip.

Then Home fades in, already filled. There is no tour and there are no tooltips. Other keys, such as MDBList and OpenSubtitles, are requested the first time a feature needs them, in place, with Not Now.

## Movies and Shows

The same layout as Home, limited to one type, so the app feels like one place.

1. A shorter hero with three slides
2. A single line of glass filter capsules: Genre, Year, Service, Rating, and In My Sources
3. Rows, until a filter is chosen:
   - **Movies:** Top 10, Picked for You, In Theaters, New on Your Services, Top Rated, Collections, then genres
   - **Shows:** Continue, New Episodes, Top 10, Picked for You, New on Your Services, Top Rated, Limited Series, then genres

Choosing a filter replaces the hero and rows with a poster grid. Active filters stay visible as filled capsules, and Clear appears at the end. Sort sits in one menu: Popular, Newest, Top Rated, Best Match, A–Z.

## Full lists

A row's chevron opens its poster grid, with the same card shape, the title floating at the top and a sort menu. Three columns on iPhone, more with width. Scroll position is kept when returning.

## Search

- **Before typing:** recent searches as plain text, then a two-column grid of genre tiles, each with artwork and one word.
- **While typing:** results appear after 250 ms. One large Top Result, then Movies, Shows, People, and matches in your notes. Hide empty groups.
- On iPhone, the search field sits at the bottom, within thumb reach. On Mac, `⌘F` focuses it from anywhere.
- Titles in your sources carry a small icon.
- No results: "Nothing for 'heet'." with the closest spelling if TMDB has one.
- Recent searches stay on the device and can be cleared.

## Library

Your things only. A large title, then one segmented control:

| Segment | Contents |
|---|---|
| Watchlist | Poster grid. Sort by added, release, runtime or best match |
| Watching | Continue cards, then shows with new episodes |
| Watched | Grid grouped by month |
| Rated | Grid with your stars beneath; a small mark where there is a note |

A source menu at the top trailing side limits any segment to one source, or opens that source's whole library. Selecting several titles allows Mark as Watched, Rate, Remove and Add to Watchlist.

At the end of Watched, one quiet line: "142 films · 31 shows · 19 days". There is no statistics dashboard.

## Person

Circular portrait on a soft color wash, name, what they are known for, and a three-line biography with MORE. Then rows: **Known For**, **In Your Library**, **Acting**, **Directing** and **Writing**, newest first. Birth date and place sit at the bottom as plain text.

## Collections

Backdrop, name, total runtime and **Play Next**, which opens the first one you have not seen. A vertical list follows, in release order, with watched checks.

## Profile menu

The profile circle opens a compact glass menu: your name, sync state in words ("Up to date"), Sources, Your Taste and Settings. The circle shows your initials or a photo. A small dot appears only when something needs you, such as a source that requires signing in.

## Sources

A plain list: icon, name, one status line ("Online · 1,204 titles") and a star for favorites. Drag to reorder. Selecting one opens its [settings](sources.md#source-settings). One **Add Source** button. Empty: "Connect something you own, and it plays here."

## Settings

Grouped the way system settings are, one level deep wherever possible. Settings exist only for real differences in taste; otherwise the app picks a good default.

| Group | Settings | Defaults |
|---|---|---|
| Playback | Preferred quality, mobile data limit, autoplay next, each skip type, resume rewind | Best, 8 Mbps, on, button, 5 s |
| Captions | Languages, style, providers, Caption Repair suggestions | System language and style, on |
| Services | Region, subscriptions | Device region |
| Spoilers | Hide episode details, blur reviews, hide scores | Off, on, off |
| Sync | Server, devices, secret sync | Off |
| Connections | API keys with status and remaining daily use | |
| Data | Export, import, clear cache, reset taste, erase everything | |
| About | Version, credits, licenses, diagnostics | |

On Mac, this is the standard Settings window. Destructive actions confirm once and say exactly what will be lost.

## Messages

- **Errors** appear where the problem is, in one sentence with one action. "Home Server isn't responding. Try again."
- **Confirmations** are the control changing state, such as `+` becoming a check. No toast repeats it.
- **Undo** replaces confirmation for anything reversible: a small capsule above the navigation for five seconds.
- **Notifications** are off. Optional local reminders for a new episode may come later; nothing else ever sends one.
