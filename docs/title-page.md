# Title page

Reference: a show page in the Apple TV app on iPhone. One scrolling page answers three questions in order: what is this, can I play it, and what else should I know?

## Floating buttons

Back at the top leading corner and Share at the top trailing corner, each in its own glass circle. There is no bar behind them, and they stay while content scrolls beneath. Share sends the title's TMDB link.

## Header

Portrait artwork fills most of the screen and runs behind the status bar. Near the bottom, it blurs into a color wash taken from the artwork. Content is centered, top to bottom:

1. **Status label**, only when useful: "New episode Friday", "All episodes available", "Leaving soon" if a source reports it
2. **Title logo**, or bold text when TMDB has none
3. **Metadata:** type, two genres, then the chosen source's icon. Tapping the icon opens the source menu
4. **Main button**, solid white and wide
5. **Second row:** a glass secondary button and a round `+`
6. **Description:** two lines with MORE
7. **Facts:** year, runtime, content rating, then quality badges

| Situation | Main button | Secondary button |
|---|---|---|
| Not started, playable | Play, or Play S1, E1 | Trailer |
| In progress | Resume S3, E9 · 50m | Start Over |
| Finished | Play Again | Trailer |
| Not in any source, on a service | Open in *service* | Trailer |
| Not available anywhere known | Add Source | Trailer |
| Unreleased | Trailer | Hidden |

With no trailer, the secondary button is hidden. After scrolling past the header, the title appears between the floating buttons in small text, still without a bar.

Badges for 4K, Dolby Vision, Atmos, CC, SDH and AD describe the version that Play would open. They come from [background checks](sources.md#background-checks) that start when the page opens, and fade in when ready. Only verified specs earn a badge. Without a source that has the title, there are no badges.

## Rows

In this order. Hide any row with no content.

### Episodes

- Heading is the season name with up and down chevrons; it opens the season menu. Hide the chevrons when there is one season.
- Opens at the next unwatched episode, not always at episode 1.
- **Episode card:** about 60% of the iPhone width. The still covers the whole card and blurs downward beneath the text: "EPISODE 1", title, three lines of description, then a play symbol with the runtime and `•••`.
- In progress shows the same small progress capsule as the [continue card](design.md#home-rows). Watched shows a check in place of the play symbol.
- Unaired episodes show their date and cannot be played.
- `•••`: Mark as Watched, Mark All Before as Watched, Choose Source, Episode Details.
- **Hide spoilers**, off by default, blurs stills and hides descriptions of unwatched episodes.

### Trailers and Bonus Content

Wide cards with the same blurred lower edge, a name and `•••`. Trailers and teasers go in the first row; clips, featurettes and behind-the-scenes videos in the second. TMDB mostly points to YouTube, so these open there. TMDB does not supply their length, so none is shown.

### Related

Portrait posters, three across with a fourth peeking in, and a small icon if the title is in your sources. Uses TMDB recommendations reordered by your [taste](recommendations.md).

### Cast & Crew

Large circular portraits with the name and then the role beneath, centered. Initials replace a missing photo. Main cast first, then creator or director and writers. Tapping opens a person page with a photo, biography and filmography.

### How to Watch

Wide dark cards with a large square icon and one action:

1. Your sources, one card each, as described below
2. Services marked as yours: "Open in Netflix"
3. Other subscriptions, free, rent and buy, behind Show All

JustWatch is credited here. Apple's card advertises a subscription; ours never does.

#### Source cards

Each source that has the title gets a card: icon, name, its best version's specs, and Play.

```text
[icon]  Home Server  ★                        Play
        4K · Dolby Vision · Atmos
        English, French · 12 subtitles · 18.2 GB
        Plays directly
```

- While checking: a quiet shimmer on the spec line only. The card is usable as soon as the title is found.
- Several versions: "3 versions" opens the full list, grouped by source, with complete video, audio, subtitle and file details.
- The version Play will use has a check, with the reason: "Favorite · plays directly". Choosing another remembers it for this title.
- Unverified specs are labeled "Reported".
- For a show, the heading names the checked episode: "S3, E9".
- Sources without the title collapse into one line: "Not found in 2 sources". Unreachable ones say so, with Retry.
- Cards appear in source order and never reshuffle while visible.

### Your Rating

Your stars and a private note. See [Your Rating](ratings.md#your-rating).

### Online Ratings

Aggregated and per-site scores with reviews. See [Online Ratings](ratings.md#online-ratings).

### About

One dark card with the title, genres in small capitals, four lines of story and MORE.

Apple also shows a Common Sense age rating. There is no source for it here, so it is left out.

### Information

Plain list, label in primary text and value in secondary: Released, Rated, Content Advisories, Region of Origin, Studio or Network, Status, and Seasons or Runtime. Show advisories only when TMDB includes them for the chosen region.

### Languages

Original Audio comes from TMDB. Audio and Subtitles list what the selected version contains, updating when you choose another, with formats in parentheses. Long lists end in MORE. Without a connected source, show Original Audio only.

### Accessibility

Short explanations of SDH, CC and AD, shown only for those the selected version has.

## Section style

- Large bold heading; a chevron only when it opens a full list
- 24 pt page margin, about 40 pt between rows
- Dark cards on the page background, no borders on text cards
- Lists are plain text, without dividers or boxes

## Movies

Same page without Episodes. A movie in a series gets a **Collection** row after the header, in release order.

## Mac, iPad and web

- Landscape backdrop across the full width, with header content at the lower leading side instead of centered
- Buttons on one line, description beside the facts
- Information, Languages and Accessibility in three columns
- Mac keeps the floating navigation pill; Back and Share sit at the window's sides
- Web keeps its sidebar and mica; the backdrop also supplies the page tint

## Loading

Artwork and title appear first from the card that was tapped. Play shows a small progress indicator while sources answer, and settles on its final label once. Rows keep reserved space so the page does not jump.
