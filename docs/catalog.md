# Catalog

TMDB supplies titles, artwork, cast, episodes, trending lists and candidate recommendations. The app queries it as needed; it does not mirror the database.

## Client rules

- Authenticate with a personal API read token, [never committed](setup.md#secrets).
- Use `append_to_response` to load a title page in one request. Up to 20 additions are allowed.
- Hold to 20 requests per second, coalesce identical requests, and honor `Retry-After` on 429. TMDB's published ceiling has varied, so do not design near it.
- Read image base URLs and sizes from TMDB's configuration response. Request the nearest size to the displayed pixels.
- Pass language and region from settings. Fall back to English when an overview is empty.

## Home rows

Rows are data: a type, a title, a query and limits. Home shows at most **ten rows** below the hero. Past that, people scroll without choosing.

| Order | Row | Built from | Hidden when |
|---|---|---|---|
| Fixed | Hero | 5–7 trending or top-pick titles with good backdrops | Never |
| Fixed | Continue Watching | Latest session per title, including the next aired episode | Empty |
| Fixed | Top 10 Shows This Week | First 10 from TMDB weekly TV trending | Never |
| Fixed | Top 10 Movies This Week | First 10 from TMDB weekly movie trending | Never |
| Fixed | Top Picks for You | [Taste engine](recommendations.md) | Fewer than 5 ratings |
| Fixed | Watchlist | Newest additions | Empty |
| Rotating | Because You Rated … | One title rated 4–5 | No such title |
| Rotating | New on Your Services | Discover, by chosen services and region | No services chosen |
| Rotating | Popular on … | One chosen service, by popularity; unnumbered | No services chosen |
| Rotating | New in Your Sources | Recently added source items | No sources |
| Rotating | Coming Up | Unaired episodes of shows in progress | Empty |
| Rotating | Top Rated | TMDB top rated with a minimum vote count | Never |
| Rotating | Genre and mood | Discover using genres and keywords | Never |

Rotating rows fill the remaining places by taste match and change once a day.

Rules:

- A show appears once in Continue Watching, at its most recent episode.
- Finishing an episode replaces it with the next aired one.
- A title appears at most twice on Home outside personal rows. Top 10 rows are exempt, because skipping a title would make the ranks wrong.
- Cached rows show at once and refresh quietly. Rows never reorder while visible.

"Top viewed" means TMDB trending and popularity. TMDB has no actual viewing figures, so labels say **Top 10 This Week**, **Trending** or **Popular**, not "Most watched". It also has no official per-service charts, so rows for a single service are never numbered.

## Title page request

Movies and shows load details with credits, images, videos, external IDs, keywords, recommendations, similar titles, content ratings and watch providers. Seasons load when opened.

## Caching

| Content | Fresh for |
|---|---|
| Trending | 1 hour |
| Watch providers | 24 hours |
| Returning show and current season | 12 hours |
| Other details | 14 days |
| Images | Until evicted, 1 GB limit |

Stale content still shows offline. Nothing survives past 150 days without a refresh, which keeps clear of TMDB's six-month limit.

## Where to watch

TMDB's provider data comes from JustWatch. It lists services by region and offer type, and includes a link to a TMDB watch page. It does **not** include direct service links.

Title pages show:

1. Connected sources that have the title, with quality
2. Subscriptions marked as yours
3. Other subscriptions, free, rent and buy

To open a service directly:

1. Use a per-title web link from Watchmode's free tier, if a key is configured. Fetch on tap and cache for no more than 30 days.
2. Otherwise open TMDB's watch page.

Web links are ordinary `https` URLs. iOS opens the matching app if that service supports universal links; otherwise the browser opens. The app does not use undocumented URL schemes.

## Attribution

About shows the TMDB logo and this sentence: *This product uses the TMDB API but is not endorsed or certified by TMDB.* Every where-to-watch section credits JustWatch.
