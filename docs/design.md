# Design

Quiet, dark and led by artwork. Apple platforms use real system components. The web has its own shell with the same rhythm. [Brand](brand.md) covers character, icon, type, motion and voice.

## Shared language

Tokens live in `spec/` and generate Swift and CSS.

| Token | Value |
|---|---|
| Spacing | 4, 8, 12, 16, 24, 32, 48, 64 |
| Corner radius | 8 small, 16 poster, 20 wide card, 28 panel; capsules for buttons. Nested corners stay concentric |
| Poster | 2:3 |
| Still and backdrop | 16:9 |
| Motion | 160 ms feedback, 280 ms transition, 450 ms hero |
| Accent | Steel blue `#7FA3C7`; used for progress and selection only |
| Background | `#0B0C0E` |
| Card | `#1A1B1E` |
| Text | White at 100%, 62% and 38%; use 38% only for disabled or decorative text |

- Always dark, in every system appearance. Artwork looks best on it, and one appearance can be made exact.
- One accent. Other color comes from artwork.
- Three text levels: primary, secondary, tertiary.
- Sentence case. Labels name the result: "Add source", "Mark as watched".
- No decorative gradients, borders around borders, or badges that carry no information.

## Components

| Component | Behavior |
|---|---|
| Hero | See [Hero carousel](#hero-carousel) |
| Poster card | Artwork only; title on hover, focus or when artwork is missing |
| Continue card | See [Home rows](#home-rows) |
| Top 10 card | See [Home rows](#home-rows) |
| Row | Bold heading with a chevron that opens the full list, optional reason, horizontal scrolling with the next card peeking in |
| Watchlist button | `+` becomes a check; the same everywhere |
| Rating | Five stars; select the current value again to clear |
| Source chip | Icon, name, quality, favorite mark |
| Skip button | Lower trailing corner, above the timeline |

## Choosing

Choices use native menus, never rows of bubbles.

- **One of several** (rating site, season, sort): the current value as plain text with up and down chevrons. It opens a system menu with a check beside the choice.
- **Filters:** one filter button in the header that opens a menu with submenus.
- **Two to four fixed views** (Library): the system segmented control.

## Icons

Every icon on Apple platforms is an SF Symbol, with no custom or third-party icons except source and service logos. Use the filled form in the tab bar and for the active state, the outline elsewhere. Confirm names in the SF Symbols app. Player icons are listed in [Player](player.md#controls).

| Use | Symbol |
|---|---|
| Home | `house.fill` |
| Movies | `film.fill` |
| Shows | `tv.fill` |
| Library | `rectangle.stack.fill` |
| Search | `magnifyingglass` |
| Filter | `line.3.horizontal.decrease` |
| Menu value | `chevron.up.chevron.down` |
| Open full list | `chevron.forward` |
| Watchlist | `plus`, then `checkmark` |
| Rating | `star.fill`, `star` |
| Share | `square.and.arrow.up` |
| More | `ellipsis` |
| Source without its own icon | `server.rack` |
| Offline | `icloud.slash` |
| Settings | `gearshape` |

Apple licenses SF Symbols for its own platforms only, so the web uses Lucide at a matching weight.

## Hero carousel

Reference: the home screen of Apple's Games app on Mac.

- Full-bleed artwork from the very top of the window, behind the navigation, covering about two thirds of a Mac window's height.
- Text sits lower leading: small eyebrow ("Trending this week"), large title or title logo, one line of description, then a wide glass button and `+`.
- The bottom of the artwork fades into the page background, so Continue Watching follows with no hard edge.
- Chevrons at both edges on Mac and iPad; swipe everywhere. Page dots sit centered near the bottom.
- Advances every 8 seconds and stops on interaction.

Two slide types:

| Type | Artwork | Button |
|---|---|---|
| Title | One full-bleed backdrop | Play, or View when nothing can play it |
| Collection | 3–4 tilted, overlapping glass-edged panels of different titles, growing toward the trailing side, over a glow sampled from their artwork | View |

Use the tilted panels only for collections, at most two per carousel, so they stay special. They shift slightly with the pointer on Mac; Reduced Motion keeps them still. On iPhone, show fewer panels above centered text.

### iPhone hero

Reference: the home screen of the Apple TV app on iPhone.

- Portrait artwork fills roughly the top three quarters of the screen, behind the status bar and header.
- Content is centered near the bottom: title logo, one metadata line (source or service icon, type, two genres, content rating), then a solid white Play button with a round glass `+` beside it.
- Use TMDB posters without text and its title logos. If there is no textless poster, crop the backdrop; if there is no logo, set the title in bold system type.
- An optional line above the logo gives the reason it is there, such as "New season" or "Because you rated *Heat* 5". TMDB has no awards data, so no award laurels.
- The current page dot stretches into a small bar that fills until the slide advances. Distant dots shrink.
- The artwork darkens toward the bottom and fades into the page. The next row's heading stays visible below it.

## Home rows

Reference: Continue Watching and the two Top 10 rows in the Apple TV app on iPhone. The same cards scale up on Mac and iPad.

### Continue card

- Wide card, about 3:2, with a 20 pt radius and a hairline edge. On iPhone, one fills about 60% of the width and the next peeks in.
- Title art with the show's logo over it, not a random episode frame.
- Small source or service icon at the top trailing corner.
- The bottom of the artwork blurs and darkens under one line: play symbol, short progress capsule, "S3, E9 · 50m". The time is what remains. Movies show only the time.
- Nothing started yet, such as the next episode: no capsule, and the line reads "Next · S3, E10".
- Tapping the card resumes. The `•••` button offers Go to Title, Mark as Watched, Choose Source and Remove from Row.

### Top 10 card

- Portrait 2:3 poster with a 16 pt radius and a hairline edge. On iPhone, three fit with a fourth peeking in.
- Large bold rank at the top leading corner, fading slightly toward its base. Darken the artwork behind it when needed.
- Title logo and one genre centered at the bottom over a soft fade.
- Use textless posters with TMDB logos. When either is missing, use the normal poster with its printed title, and keep only the rank.
- VoiceOver reads "Number 2, Bad Monkey, comedy".

The movie and show page has its own document: [Title page](title-page.md).

## Apple platforms

Target iOS 26 and macOS 26 or later so the system supplies current materials.

- **Mac and iPad:** no sidebar. One floating glass pill, centered at the top, holds, in order, Home, Movies, Shows, Library and Search. Search is an icon. A round profile button at the top trailing corner opens Sources, Sync and Settings.
- **No bar behind the pill.** Hide the toolbar background, its separator and the system scroll-edge shading. Artwork and scrolling content pass directly beneath. Only the pill, the profile button and the window buttons float above it.
- Keep controls readable through their own glass. If bright artwork still hurts contrast, darken that artwork locally; never add a strip across the window.
- Pages without a hero start their content below the pill, still with no bar. In narrow windows, the pill collapses to the current section and a menu.
- Try the system top tab bar first. If it cannot lose its background on Mac, place a custom glass pill in the toolbar, with the same keyboard and VoiceOver behavior.
- **iPhone navigation:** a floating glass bar at the bottom with the same five: Home, Movies, Shows, Library, Search. Icon above label; the selected tab uses the accent. Content scrolls beneath it.
- **Five tabs on iPhone** is what the system tab bar is built for, so use it as is. Do not add a sixth.
- **Watchlist** is the first section of Library on every platform, and keeps its row on Home.
- **iPhone header:** a large bold page title at the leading edge and a round profile button at the trailing edge, level with each other. It floats over the hero with no bar behind it and scrolls away with the page. The profile button opens Sources, Sync and Settings, as on Mac.
- Use standard toolbars, menus, sheets, context menus and SF Symbols.
- Let the system draw glass and only on controls and navigation, never behind long text or on posters.
- Use system text styles so Dynamic Type works.
- On Mac: full menu bar, keyboard shortcuts, resizable windows, Settings scene, hover states.
- Posters expand into title pages with a zoom transition; otherwise use system motion.

## Web

The web version should look at home in a browser, not like a Mac screenshot.

- Collapsible left sidebar with the same five sections in the same order: 240 px open, 64 px collapsed, and a bottom bar below 720 px.
- Self-hosted Inter Variable, with a system fallback. No San Francisco font and no SF Symbols; their licenses do not cover this use. Use Lucide icons.
- No traffic-light buttons, imitation toolbars or glass controls.

### Mica

Windows mica tints a window using the desktop wallpaper. Browsers cannot read the wallpaper, so Steel Screen uses current artwork instead:

1. Shrink the artwork to 32 px and blur it once.
2. Stretch it across a fixed layer behind the page.
3. Cover it with the background color at about 88% and a faint noise texture.
4. Place the sidebar directly on it and the content on a slightly more opaque sheet.
5. Cross-fade over 450 ms when the featured title changes.

This avoids continuous `backdrop-filter` work while scrolling. Title artwork needs to permit cross-origin canvas use, or the server supplies the small image. With reduced transparency or high contrast, use a solid background.

## Accessibility

- WCAG 2.2 AA contrast, including text over artwork. Use a scrim rather than hoping.
- Full keyboard and VoiceOver support; each row is a named group.
- Targets of at least 44 pt on touch.
- Reduced Motion stops hero movement and replaces zooms with fades.
- Never rely on color alone.
- Progress reads as "42 percent watched, 18 minutes left".
