# Layouts

What every screen looks like. Sizes are iPhone first at 393 pt wide, then the change for Mac. Colors, type and spacing come from [Design](design.md) and [Brand](brand.md).

## Frame

| | iPhone | Mac |
|---|---|---|
| Page margin | 20 | 48 |
| Gap between rows | 36 | 48 |
| Heading to content | 12 | 16 |
| Card gap | 12 | 20 |
| Poster grid | 3 columns | As many 180 pt columns as fit |
| Reading width | Full | 680 |
| Top clearance without a hero | Below the header | 96, below the pill |
| Bottom clearance | 110, past the tab bar | 64 |

## Coverage

| Screen | Visual source |
|---|---|
| Home, Mac | Your Games app reference |
| Home and rows, iPhone | Your Apple TV references |
| Title page | Your six Apple TV references |
| Ratings | Your App Store reference |
| Player | QuickTime, as you described |
| Everything below | Designed here |

## Launch

Near-black with the icon's single line of light at the center. It widens and dissolves into Home. If Home takes longer than a second, placeholders appear instead. Never hold the launch screen for effect.

## First launch

```text
┌───────────────────────┐
│                       │
│   slow, dim backdrop  │
│                       │
│                       │
│  Connect the catalog  │  large title, leading
│  Steel Screen uses    │  secondary, two lines
│  TMDB for everything  │
│  you browse.          │
│ ┌───────────────────┐ │
│ │ API token       ✓ │ │  check fades in when valid
│ └───────────────────┘ │
│  Get a token ↗        │
│                       │
│ ┌───────────────────┐ │
│ │     Continue      │ │  white; dim until valid
│ └───────────────────┘ │
│    Use my server      │
└───────────────────────┘
```

Steps share this frame: text and controls in the lower half, with Skip in the top trailing corner after step one. No progress dots. Services are a four-column grid of rounded icons that brighten when chosen. Favorites are a three-column poster grid, each opening its stars in place. Mac centers a 440 pt column over the backdrop.

## Movies and Shows

```text
┌───────────────────────┐
│ Movies             (R)│
│      hero, 55%        │
│      • ━ •            │
│ (Genre)(Year)(Service)│  glass capsules, scroll sideways
│                       │
│ Top 10 Movies ›       │
│ ▯1  ▯2  ▯3  ▯        │
│ Picked for You ›      │
│ ▯   ▯   ▯   ▯        │
└───────────────────────┘
```

Filter capsules stick beneath the header when they reach it. Genre opens a menu; Year opens decades first. With a filter on, the hero folds away in one motion and the grid rises. The active capsule becomes white with black text. On Mac, the capsules sit centered beneath the hero.

## Poster grid

Used by full lists, filters and Library.

```text
│ ‹                  ⇅ │
│ Top Rated             │
│ ▯    ▯    ▯          │
│ ▯    ▯    ▯          │
```

Posters only. In Rated, a line of small stars sits beneath. On Mac, hovering lifts a poster by 3% and shows its title and year below without moving its neighbors.

## Search

```text
Before typing              While typing
┌───────────────────────┐  ┌───────────────────────┐
│ Search             (R)│  │ ┌────┐ Heat           │
│ heat                  │  │ │    │ Movie · 1995   │
│ ted lasso             │  │ └────┘ ▶  +           │
│                       │  │ Movies ›              │
│ ┌────────┐┌────────┐  │  │ ▯   ▯   ▯   ▯        │
│ │ Crime  ││ Comedy │  │  │ People ›              │
│ └────────┘└────────┘  │  │ ○   ○   ○            │
│ ┌────────┐┌────────┐  │  │ In your notes         │
│ │ Sci-Fi ││ Drama  │  │  │ "…the diner scene"    │
│ (🔍 Search          ) │  │ (🔍 heat            ×)│
└───────────────────────┘  └───────────────────────┘
```

Genre tiles are 16:9 artwork, darkened, with one bold word lower leading. On Mac, a wide glass field sits below the pill, and the top result is a landscape card.

## Library

```text
┌───────────────────────┐
│ Library          ⌄ (R)│  ⌄ filters by source
│ [Watchlist|Watching|Watched|Rated]
│                       │
│ 24 titles          ⇅  │
│ ▯    ▯    ▯          │
│ ▯    ▯    ▯          │
└───────────────────────┘
```

The segmented control is the system glass style and sticks. Watching uses continue cards in one column on iPhone and three on Mac. Watched has month headings that stick. In selection mode, chosen posters dim with a white check, and a glass bar with the actions replaces the tab bar.

## Person

Wash of color from the portrait, a 140 pt circle centered on iPhone, then name, "Actor · Director", biography and rows. On Mac the portrait is 200 pt at the leading side with text beside it. Filmography opens as a plain text list: year, title, role.

## Cast, full list

Two-column grid of circles on iPhone and six on Mac, under **Cast** and **Crew** headings.

## Collection

```text
│ backdrop              │
│ The Godfather         │
│ 3 films · 8h 59m      │
│ ( ▶ Play Next       ) │
│ ▯ The Godfather     ✓ │
│   1972 · 2h 55m       │
│ ▯ Part II             │
│   1974 · 3h 22m       │
```

## Episode details

A half-height sheet on iPhone and a 560 pt sheet on Mac: still across the top, "S3, E9", title, air date and runtime, full description, guest cast circles, then Play and Mark as Watched.

## Source versions

```text
│ Versions            ✕ │
│ Home Server        ★  │
│ ✓ 4K · Dolby Vision   │
│   Atmos · 62 GB       │
│   Favorite · direct   │
│   1080p · 9 GB        │
│ Cabin Server          │
│   1080p · 11 GB       │
```

Plain rows, no cards. A disclosure arrow opens full track lists in place. All Ways to Watch uses the same sheet, grouped Subscription, Free, Rent and Buy.

## Note composer

```text
│ Cancel  Your Note  Save│
│ ▯  Heat                │
│    1995   ★ ★ ★ ★ ☆   │
│ ────────────────────── │
│ Title                  │  Title 2, semibold
│ Write something…       │  Body
```

No boxes around the fields: it should feel like a page. Mac sheet is 520 × 480. The review reader uses the same page without editing, ending with the source icon and a link.

## Player states

| State | Appearance |
|---|---|
| Opening | Backdrop dimmed behind the title logo; the brand's line of light runs across the scrubber |
| Buffering | Same line on the scrubber. A small spinner replaces play only after one second |
| Skip | White-on-glass capsule above the bar, trailing |
| Next episode | 300 pt glass card: still, "S3, E10", title, a ring counting down around play, ✕ |
| Still watching? | Video pauses and dims. One line and two buttons, lower leading: Keep Watching, Stop |
| Finished | Backdrop returns with five stars, then Next, Related or Done |
| Failed | One sentence above the bar with Try Again and Change Source; the last frame stays visible |
| Caption Repair | Strip above the bar: `− 0.5  − 0.05  +1.25 s  + 0.05  + 0.5   Tap to Sync   Auto-fix` |
| Repair preview | Strip shows "Shift 2.3 s later" with Compare, Apply and Cancel |
| Consensus | Side panel: each file on one line with a thin agreement bar; the active one marked |

## Sports

```text
┌───────────────────────┐
│ Sports             (R)│
│  badge   20–17  badge │  hero: blurred team colors
│      Live · 4th 2:08  │
│ Your Teams ›          │
│ ┌──────────┐┌─────── │
│ │ ◐ 20  ◑ 17│        │
│ │ Live · NFL│        │
│ └──────────┘└─────── │
│ Today ›               │
│ 7:30  ◐ Jets  ◑ Bills │  plain rows by league
└───────────────────────┘
```

Badges sit on a dark card with a soft wash of both team colors. No photography is assumed. **Game page:** large badges and score, status, Where to Watch, Venue, then each team's next games. **League page:** day selector, schedule and standings. **Team page:** badge, Follow, next game, results.

## Profile menu

```text
        ╭──────────────────╮
        │ (R)  Your name   │
        │      Up to date  │
        │ Sources        3 │
        │ Your Taste       │
        │ Settings         │
        ╰──────────────────╯
```

It grows out of the circle and shrinks back into it.

## Sources

Rows are 64 pt: a 40 pt icon, name over status, star trailing. **Adding** is one sheet whose content changes in place:

1. One large address field. Typing pauses, then "Jellyfin · Home Server" appears below with its icon.
2. Sign in: Quick Connect code in large fixed-width digits, or Use Password.
3. Checks tick off line by line: Connected, Signed in, Found titles, Can play.
4. Name, icon and favorite, on a live preview of the finished card.

**Custom API mapper** on Mac is two columns: response at the leading side, the app's fields at the trailing side. Click a field, then a value. Chosen values glow in the accent, and a working title card previews above. On iPhone, each field opens the response as a list to choose from.

**Needs matching:** item name, three poster suggestions, and Search.

## Account

**Add Device:** QR code on a white rounded square with the eight-character code beneath in two groups, and the minutes left. **Approve:** device name, platform and two buttons. **Linking:** two columns, This Device and Server, with counts, and three choices beneath with Merge selected.

## Your Taste

Two plain text groups, **You love** and **Not for you**, with words sized in three steps by strength. Tap one for why, with Remove. No charts.

## Settings

Described in [Settings](settings.md#layout). System grouped lists on near-black, without colored icon tiles.

## Web frame

Sidebar on mica, content on a slightly lighter sheet with one 12 px top-leading corner. Collapsed items show icons with tooltips. The profile circle sits at the sidebar's foot. Menus and sheets are solid `#1A1B1E` with a hairline edge.

## Shared states

| State | Appearance |
|---|---|
| Loading | Real card shapes in `#1A1B1E`, breathing slowly |
| Empty | One secondary line at the vertical center and, if useful, one text button. No illustration |
| Offline | Cloud symbol beside the profile circle; unavailable posters at 40% |
| Error in a row | The row keeps its height: one line and Try Again |
| Missing poster | `#1A1B1E` card with the title in semibold, lower leading |
| Back from another app | Small card above the navigation: "Finish *Heat*?" with Finished, Still Watching, ✕ |
