# Captions

## Where subtitles come from

In order:

1. Tracks inside the file
2. Tracks supplied by the source
3. OpenSubtitles
4. Custom subtitle APIs, using the same [mapping approach](sources.md#custom-api)
5. A file you choose or drop on the player

Supported text formats: SRT, WebVTT and ASS/SSA. Image formats such as PGS play where the engine supports them; they can be shifted but not compared by text.

### OpenSubtitles

- Needs an API key and an identifying User-Agent. Signing in raises the download limit.
- The help center lists 5 downloads a day without an account and 20 with a free one. Other sources give different numbers, so read the remaining count from responses.
- Searches are cheap; downloads are scarce. Download only on selection or after an explicit repair request, and cache every file.
- Match by file hash first, then by ID with season and episode, then by release name.

Ranking: hash match, language, hearing-impaired preference, release similarity, human-made over machine-translated, then downloads and rating.

## Display

Size, font, weight, color, background, edge and vertical position, with a live preview. System caption preferences are the default. ASS styling can be kept or replaced. Captions move up while controls are visible.

## Caption Repair

Caption Repair lives in the player's captions menu. Its icon is a caption bubble with a small adjustment mark, and the captions button repeats its state. It reflects the current track:

| State | Meaning |
|---|---|
| Plain | Not checked |
| Check | Matches the reference |
| Adjusted | A repair is active |
| Warning | Probably the wrong file |

State is never shown by color alone.

### Level 1: nudge

- Steps of 50 ms and 500 ms, plus a fine slider. Changes apply instantly.
- **Tap to sync:** choose a line, then tap when you hear it. One line sets an offset.
- A second line, at least 10 minutes later, also corrects drift.

For subtitle times `s₁, s₂` and heard times `h₁, h₂`:

```text
scale  = (h₂ − h₁) / (s₂ − s₁)
offset = h₁ − scale × s₁
time′  = scale × time + offset
```

Reject a scale outside 0.90–1.10 and ask for the lines again.

### Level 2: auto-fix

Choose the best available reference:

1. An embedded text track, in any language
2. Another subtitle whose file hash matches
3. Speech detected in the audio

Then:

1. Reduce both sides to time spans.
2. Try common frame-rate ratios: 23.976, 24 and 25 against each other.
3. Find the best single offset.
4. Allow splits where a cut or ad break moved everything after it.
5. Accept the simplest result that fits nearly as well as the best.

Alignment uses `alass-core`, compiled for Apple platforms and WebAssembly. It works on timing alone, so the languages may differ.

Audio reference is a fallback and needs decoded audio. AVPlayer does not offer an audio tap for HLS, so it is unavailable for those streams.

Show a preview before applying: "Shift 2.3 s later", "Correct 25 fps drift", or "3 sections moved". Below the confidence threshold, suggest a different file instead.

### Level 3: consensus

Runs only when asked, because it uses downloads. It states the cost first: "Compares 4 files and uses 3 downloads."

1. Gather 3–5 candidates in one language.
2. Normalize text: lowercase; remove styling, punctuation, speaker names, sound descriptions and adverts.
3. Match lines by text similarity while keeping their order.
4. Remove each pair's overall timing difference.
5. Cluster files by text coverage and remaining timing error.
6. Compare the active file with the largest cluster.

| Finding | Evidence | Suggested action |
|---|---|---|
| Wrong episode | Little matching text anywhere | Switch file |
| Different cut | Timing difference jumps at certain points | Split and align |
| Frame-rate drift | Timing difference grows steadily | Rescale |
| Constant offset | One steady difference | Shift |
| Missing lines | A gap the others fill | Switch file |
| Odd line | One line disagrees with the rest | Flag it, never rewrite it |

Two files cannot form a majority. With fewer than three usable files, report a comparison, not an outlier.

Thresholds start as: under 25% matching text means wrong episode; under 150 ms median error means matched; over 500 ms means repair needed. Tune them against the [fixture set](testing.md#caption-fixtures).

### Stored result

```json
{
  "fingerprint": "src_2:item_981:7340032000:3012000",
  "subtitle_id": "opensubtitles:123456",
  "segments": [
    { "from_ms": 0, "scale": 1.0, "offset_ms": 2300 },
    { "from_ms": 1510000, "scale": 1.0, "offset_ms": 32300 }
  ],
  "method": "auto",
  "confidence": 0.94
}
```

The original file is never changed. Reset removes the repair.
