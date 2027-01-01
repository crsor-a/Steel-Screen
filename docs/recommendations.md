# Recommendations

Ratings build a taste profile on the device. Scoring is plain arithmetic, so every suggestion can explain itself.

TMDB's API terms restrict use with machine-learning or AI applications. This design uses no trained model, embeddings or language model. Adding one needs TMDB's written permission first.

## Signals

| Signal | Value |
|---|---|
| 1–5 stars | `stars − your average`, limited to −2…+2 |
| Watched, unrated | +0.4 |
| Rewatched | +0.8 |
| Added to watchlist | +0.2 |
| Abandoned before 25% and untouched for 30 days | −0.4 |
| More like this | +1.0 |
| Not interested | −1.5, and hidden |

A star rating replaces the implicit signals for that title. Your average starts at 3 and moves gradually:

```text
average = (3 × 5 + sum of stars) / (5 + number of ratings)
```

Signals halve in influence every two years but never drop below 30%.

## Features

| Group | Examples | Group weight |
|---|---|---|
| Keywords | heist, time loop | 0.28 |
| Genres | thriller, documentary | 0.22 |
| Director or creator | | 0.18 |
| Cast, top five | | 0.12 |
| Language and country | Korean, France | 0.08 |
| Era | 1990s | 0.06 |
| Runtime and format | short film, limited series | 0.06 |

Each feature weight is shrunk so one title cannot define it:

```text
weight(f) = Σ (signal × age) / (Σ age + 4)
```

Common features count less, so "drama" does not drown out "submarine".

## Ranking

1. **Collect** up to 500 candidates: TMDB recommendations and similar titles for your favorites, discover queries on strong features, trending, and the watchlist.
2. **Remove** watched, hidden, unreleased and low-information titles.
3. **Score:**

```text
score = 0.70 × taste match
      + 0.15 × vote quality     (adjusted for few votes)
      + 0.10 × available to you (sources and services)
      + 0.05 × freshness
```

4. **Diversify.** Choose titles one at a time, penalizing similarity to those already picked. At most two per franchise and three per director in a row.
5. **Explore.** About one in ten comes from outside the strongest features.

Recompute after a rating and once a day. Keep a row stable for the day so Home does not shuffle.

## Cold start

Onboarding offers a grid of well-known, varied titles to rate, skippable at any time. Before five ratings, Home shows Trending and Top Rated. Before 20, Top Picks blends the profile evenly with vote quality.

## Explanations

Each pick stores its two strongest reasons: "Because you rated *Heat* 5" or "Heist films · directed by Michael Mann". Show a match percentage only after 20 ratings.

**Your Taste** in Settings lists strongest likes and dislikes. Any item can be removed, and the profile can be reset without deleting ratings.
