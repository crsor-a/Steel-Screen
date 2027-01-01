# Data model

## Identity

TMDB IDs are canonical.

```text
movie:603
show:1396
episode:1396/2/5      show / season / episode
```

`MediaRef` carries the canonical key plus known external IDs (IMDb, TVDB). TVDB matters: [TheIntroDB](player.md#segments) uses it as its primary identity.

### When numbering disagrees

Anime and some DVD releases number episodes differently from TMDB. Match in this order:

1. Episode external ID
2. Season and episode number, if the title or air date agrees
3. A saved manual mapping
4. Ask once, then save the mapping for the whole season

Never guess silently. Marking the wrong episode as watched is worse than asking.

## Tables

Times are UTC milliseconds. Positions and durations are integer milliseconds.

| Table | Key fields | Synced |
|---|---|---|
| `media_cache` | key, payload, language, fetched_at, expires_at | No |
| `external_id` | media_key, provider, value | No |
| `watchlist_item` | media_key, added_at, removed_at | Yes |
| `rating` | media_key, stars (1–5), rated_at | Yes |
| `note` | media_key, title, body, created_at, updated_at, deleted_at | Yes |
| `note_draft` | media_key, title, body, stars, updated_at | No |
| `play_session` | id, media_key, source_id, version_id, started_at, updated_at, position, duration, state | Yes |
| `watch_state` | media_key, status, play_count, last_watched_at | Derived |
| `source` | id, kind, name, icon, base_url, favorite, sort_order, enabled, settings | Yes, without secrets |
| `source_item` | source_id, remote_id, media_key, updated_at | No |
| `version_cache` | source_id, media_key, version_id, specs, verified, checked_at | No |
| `site_score` | media_key, site, score, scale, count, fetched_at | No |
| `review_cache` | media_key, site, review_id, payload, fetched_at | No |
| `episode_mapping` | source_id, remote_id, media_key | Yes |
| `caption_repair` | fingerprint, subtitle_id, transform, method, confidence | Yes |
| `caption_file` | subtitle_id, provider, language, path, hash | No |
| `segment` | media_key, fingerprint, kind, start, end, origin | User-made only |
| `taste_feature` | feature, weight, evidence | Derived |
| `feedback` | media_key, kind (`not_interested`, `more_like_this`) | Yes |
| `followed_sport` | provider, kind (team or league), remote_id | Yes |
| `preference` | name, value | Yes |
| `register` | see below | Transport |
| `progress_outbox` | connection_id, session_id, event, position, attempts | No |
| `subtitle_quota` | connection_id, remaining, resets_at | No |

Derived tables can be deleted and rebuilt at any time.

### Stable references

- **Fingerprint** identifies a video file: source ID, remote item ID, size and duration, plus the OpenSubtitles hash when byte ranges are available. Caption repairs attach to this, never to the title, because different releases have different timing.
- **Source secrets** live in Keychain under the source ID. The database never contains them.

## Watch state

| Status | Rule |
|---|---|
| `unwatched` | No meaningful session |
| `in_progress` | Past 60 seconds or 2%, whichever is earlier, and not complete |
| `watched` | Credits segment reached, 90% reached, or marked by hand |

A new session on a watched title increments `play_count` only when it completes. Shows derive their state from aired episodes; season 0 is ignored.

## Registers

Every synced value is a register: one field of one thing, with the time it was set. Synced tables above are readable views of registers, updated in the same transaction.

```json
{
  "entity": "rating",
  "key": "movie:603",
  "field": "stars",
  "value": 5,
  "time": 1798761600000,
  "counter": 0,
  "device": "mac-7f2c"
}
```

Locally, each also has a `dirty` mark until it is uploaded. `time` and `counter` form a hybrid logical clock. The newest wins; see [Framework](framework.md#everything-synced-is-a-register).

## Retention

- TMDB content refreshes well inside its six-month cache limit; see [Catalog](catalog.md#caching).
- A session's progress is one register, so updates replace each other.
- Settings → Data exports everything except secrets and TMDB content as JSON.
