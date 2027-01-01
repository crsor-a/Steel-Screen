# Testing

Most risk sits in matching, merging, timing and real media files, so testing concentrates there.

| Layer | Approach |
|---|---|
| Model, merge, taste | Unit tests and shared fixtures run by Swift and TypeScript |
| Database | Every migration from every released version |
| Catalog and sources | Recorded, scrubbed responses; no live calls in CI |
| Jellyfin | Integration tests against a disposable container |
| Caption core | Rust unit tests plus the fixture set |
| Player | Scripted fake engine, then a manual device matrix |
| Server | API tests, including refused relay requests |
| UI | Main flows, plus snapshots at standard, large and largest text sizes |

## Merge properties

With random operations across three devices, applying them in any order, or twice, gives the same result. Named cases: a rewatch after completion, add and remove while offline, clock skew of one hour, delete against an older edit.

## Caption fixtures

Use public-domain or self-written subtitles. Generate variants with known answers:

- Shifted by ±0.2, 2 and 45 seconds
- Converted between 23.976, 24 and 25 fps
- 30 seconds inserted or removed mid-file
- 10% of lines missing, reworded or merged
- Wrong episode
- Another language with the same timing
- Advert lines at the start and end

Targets: 95% of lines within 200 ms after repair on generated cases, and no wrong-episode file accepted.

## Media matrix

H.264 MP4; HEVC 10-bit MKV; AV1; HDR10; Dolby Vision; AAC, E-AC-3 and DTS; SRT, ASS and PGS; an HLS transcode. Test start, seek, track change, pause for 10 minutes, Picture in Picture, and network loss. Record which engine handled each.

Use files you own or open films such as Blender Foundation releases.

## Acceptance checks

1. Stop on Mac; within 35 seconds iPhone offers the same position.
2. Force quit during playback; at most five seconds of progress is lost.
3. Turn off the sync server; browsing history, rating and playback still work, and changes arrive when it returns.
4. Disconnect the favorite source; Play uses another source that has the title.
5. Finish an episode; the next becomes current everywhere.
6. Repair captions, close, and resume; the repair is still active.
7. Open a title held by two sources with one offline; the working source shows specs, Play works, and the server records no playback session.
8. Scrub a three-hour film and land within two seconds of a chosen moment using Fine speed.
9. Use the app with keyboard only, then with VoiceOver only.
