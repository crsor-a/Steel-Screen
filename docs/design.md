# Design

Quiet, dark-first and led by artwork. Apple platforms use real system components. The web has its own shell with the same rhythm.

## Shared language

Tokens live in `spec/` and generate Swift and CSS.

| Token | Value |
|---|---|
| Spacing | 4, 8, 12, 16, 24, 32, 48, 64 |
| Corner radius | 8 control, 12 card, 20 panel |
| Poster | 2:3 |
| Still and backdrop | 16:9 |
| Motion | 160 ms feedback, 280 ms transition, 450 ms hero |
| Accent | Steel blue `#7FA3C7`; used for progress and selection only |
| Dark background | `#0B0C0E` |
| Light background | `#F5F6F7` |

- One accent. Other color comes from artwork.
- Three text levels: primary, secondary, tertiary.
- Sentence case. Labels name the result: "Add source", "Mark as watched".
- No decorative gradients, borders around borders, or badges that carry no information.

## Components

| Component | Behavior |
|---|---|
| Hero | See [Hero carousel](#hero-carousel) |
| Poster card | Artwork only; title on hover, focus or when artwork is missing |
| Progress card | 16:9 still, thin progress line, "S2 E5 · 18 min left" |
| Row | Title, optional reason, horizontal scrolling with edge peek |
| Watchlist button | `+` becomes a check; the same everywhere |
| Rating | Five stars; select the current value again to clear |
| Source chip | Icon, name, quality, favorite mark |
| Skip button | Lower trailing corner, above the timeline |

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

## Apple platforms

Target iOS 26 and macOS 26 or later so the system supplies current materials.

- **Mac and iPad:** no sidebar. One floating glass pill, centered at the top, holds Home, Movies, Shows, Watchlist, Library and a search icon. A round profile button at the top trailing corner opens Sources, Sync and Settings.
- **No bar behind the pill.** Hide the toolbar background, its separator and the system scroll-edge shading. Artwork and scrolling content pass directly beneath. Only the pill, the profile button and the window buttons float above it.
- Keep controls readable through their own glass. If bright artwork still hurts contrast, darken that artwork locally; never add a strip across the window.
- Pages without a hero start their content below the pill, still with no bar. In narrow windows, the pill collapses to the current section and a menu.
- Try the system top tab bar first. If it cannot lose its background on Mac, place a custom glass pill in the toolbar, with the same keyboard and VoiceOver behavior.
- **iPhone:** tabs for Home, Search, Watchlist and Library. Sources and Settings open from Library.
- Use standard toolbars, menus, sheets, context menus and SF Symbols.
- Let the system draw glass and only on controls and navigation, never behind long text or on posters.
- Use system text styles so Dynamic Type works.
- On Mac: full menu bar, keyboard shortcuts, resizable windows, Settings scene, hover states.
- Posters expand into title pages with a zoom transition; otherwise use system motion.

## Web

The web version should look at home in a browser, not like a Mac screenshot.

- Collapsible left sidebar: 240 px open, 64 px collapsed, and a bottom bar below 720 px.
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
