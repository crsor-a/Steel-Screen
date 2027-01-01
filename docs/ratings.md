# Ratings

Two sections on the [title page](title-page.md): **Your Rating** for your stars and note, then **Online Ratings** for everyone else's. They share a look, but your stars never enter the online score.

## Your Rating

The single-person version of the Online Ratings layout.

- **Heading:** "Your Rating", with no chevron or selector
- **Leading side:** your rating as the same very large number, such as "4". Before rating, a dimmed "–"
- **Trailing side:** five large stars you can set, in place of the average. Below them, where the count would be: "Tap to rate", then "Rated Jan 1"
- **Below:** a **Write a Note** button. Once saved, your note replaces it as a card in the review style, with title, stars, date and text

Tap a star or slide across them; whole stars only. Changes save at once with a light haptic. Tap the current star again to clear it. VoiceOver treats the stars as one adjustable control.

### Note composer

Opens as a sheet on iPhone and iPad, a sheet on the window on Mac, and a dialog on the web.

1. **Top:** Cancel, "Your Note", **Save**
2. Poster thumbnail, title and year, with the same five stars
3. **Title** field, optional, one line
4. **Body** field, which grows with the text

Rules:

- Save is available once the title or body has text. Stars are optional, and changes made here apply only on Save.
- The cursor starts in the title field. `⌘↩` saves and `Esc` cancels.
- Drafts save as you type and return if the app closes. Cancel with changes asks: **Delete Draft** or **Keep Editing**.
- Tapping a saved note opens it to edit. Its `•••` menu has Edit, Copy and Delete. Delete asks first.
- Clearing the stars keeps the note, and deleting the note keeps the stars.
- One note per movie or show. Season and episode notes can come later.

Notes are private. They are never posted to TMDB, Trakt or anywhere else, and do not affect recommendations; only stars do. They appear in Library under Rated, and Search finds their text.

## Online Ratings

A section that gathers scores and reviews from popular sites.

Reference: Ratings & Reviews in the App Store.

### Layout

1. **Heading:** "Online Ratings" with a chevron that opens the full page
2. **Source menu:** a dropdown on the heading's line, at the trailing side
3. **Score:** a very large number at the leading side; five partly filled stars and the rating count at the trailing side
4. **Summary line**
5. **Top Reviews:** side-scrolling dark cards with the next one peeking in

#### Selector

The current choice appears as plain text with up and down chevrons, such as "Aggregate". Tapping it opens a system menu.

`Aggregate` comes first and is selected by default. Each site follows with its icon and name: IMDb, Rotten Tomatoes, Metacritic, Letterboxd, Trakt, TMDB. Show only sites with a score or review for this title. The current choice has a check. The section below cross-fades without changing the page position.

#### Aggregate

- The number is out of 5, with one decimal.
- The count reads "6 sources · 2.1M ratings".
- Cards mix reviews from every site that provides them. Each card ends with its source icon and name **below the review text**.

#### One source

- Shows only that site's score, in its own scale: 8.4/10 for IMDb, 92% for Rotten Tomatoes, 81/100 for Metacritic. Stars show the converted value where a conversion makes sense.
- Rotten Tomatoes shows critic and audience scores side by side when both exist.
- Shows only that site's reviews. Cards omit the source line, since it is already selected.
- When a site gives no review text, show its score and a **Read reviews on …** link that opens the site.

#### Review card

Title if there is one, the reviewer's stars, date and name, then up to six lines. Tapping opens the full text with a link to the original. Missing stars are left out, not shown as zero.

Reviews marked as spoilers stay blurred until tapped. Reviews are also blurred when Hide Spoilers is on and the title is unwatched.

#### Full page

The same selector, a comparison of every score, and all reviews, loaded as you scroll. Sort by most liked, newest, highest or lowest, limited to the choices the site supports.

### Where data comes from

| Site | Score | Review text | Access |
|---|---|---|---|
| TMDB | Yes | Yes | TMDB |
| Trakt | Yes | Yes, as comments | Trakt |
| IMDb | Yes | No, link out | OMDb or MDBList |
| Metacritic | Yes | No, link out | OMDb or MDBList |
| Rotten Tomatoes | Yes | No, link out | OMDb or MDBList |
| Letterboxd | Yes | No, link out | MDBList |

- MDBList is the first choice because one request covers the most sites. OMDb is the fallback. Both are reported to allow 1,000 free requests a day.
- Letterboxd's own API currently excludes personal projects.
- Review text comes only from APIs that offer it. The app does not scrape review sites.

```swift
protocol RatingsProvider: Sendable {
    func scores(for item: MediaRef) async throws -> [SiteScore]
    func reviews(for item: MediaRef, page: Int) async throws -> ReviewPage
}
```

### The aggregate number

1. Convert average-style scores to a 0–5 scale: IMDb, TMDB and Trakt out of 10, Metacritic out of 100, Letterboxd as is.
2. Leave **Rotten Tomatoes** out of the average. Its percentage counts how many reviews were positive, not how good they said it was: 95% does not mean 4.75 stars. It still appears in the selector and comparison.
3. Weight each site by how many ratings it has, up to a limit, so a huge site cannot drown out the rest:

```text
weight = min(1, log10(ratings + 1) / 4)
score  = Σ (weight × converted score) / Σ weight
```

Metacritic uses a fixed weight of 0.75, since it counts critics, not users. Ignore sites with fewer than 10 ratings. With fewer than two usable sites, hide Aggregate and select the first site.

Tapping the number explains it and lists what went in.

### Summary line

One plain sentence built from the numbers:

- "Critics and audiences agree."
- "Audiences like it more than critics."
- "Opinions are split: 2.9 on Metacritic, 4.2 on IMDb."

There is no written AI summary. TMDB restricts AI use of its content, and other sites' terms would need checking first. If added later, it must exclude TMDB text, run on the device, and say it was generated.

### Loading and limits

- Load scores when the title page opens and reviews when the section nears the screen.
- Keep scores for 24 hours, or 7 days for titles over a year old. Keep reviews for 24 hours.
- When a daily limit is reached, show saved scores with their age.
- One failed site disappears from the selector without affecting the others.

Online scores do not feed the taste profile. [Recommendations](recommendations.md) use TMDB's vote quality only.
