# Player

## Engines

| Engine | Used for |
|---|---|
| AVPlayer | HLS, and MP4 or MOV with Apple-supported codecs |
| AetherEngine | MKV, WebM, styled or image subtitles, other codecs |

Both sit behind `PlaybackEngine`, so either can be replaced. AetherEngine is a good fit on paper (see [Decisions](decisions.md#5-aetherengine-beside-avplayer)) but young. Milestone 2 starts with a short trial of both engines on real files before any player UI is built.

If direct playback fails, try the other engine, then ask the source for a transcode, then show an error with other versions. Keep the position throughout.

## Controls

The interface is custom and shared by both engines.

- **Main:** play, ±10 seconds, timeline, volume, audio, subtitles, Caption Repair, source, speed, Picture in Picture, full screen
- **Timeline:** segment markers, chapters, and preview images when available
- **Mac keys:** Space, ←/→, ↑/↓, `F`, `M`, `C` captions, `S` skip, `N` next, `[` and `]` nudge captions
- **iPhone:** tap for controls, double-tap a side to seek

Controls fade after three seconds, but stay while paused, focused or under VoiceOver. System Now Playing and media keys work on both platforms.

## Session

```mermaid
stateDiagram-v2
  [*] --> Resolving
  Resolving --> Loading
  Loading --> Playing
  Playing --> Paused
  Paused --> Playing
  Playing --> Recovering: failure
  Recovering --> Playing
  Recovering --> Failed
  Playing --> Finished
  Paused --> Stopped
  Playing --> Stopped
```

## Progress

| Destination | When |
|---|---|
| Local database | Every 5 seconds of playback |
| Source | Every 10 seconds |
| Sync provider | Every 30 seconds |
| All three | Pause, seek end, track or version change, app backgrounding, stop |

- Failed source reports retry with the newest position only; intermediate positions are discarded.
- Resume rewinds five seconds and starts over if the title was finished.
- Seeking to the end does not mark a title watched unless playback continues for 10 seconds there.

## Segments

Kinds: `recap`, `intro`, `credits`, `preview`, `commercial`.

Use the first origin that has each kind:

1. Markers you created for this file
2. Markers from the source, such as Jellyfin
3. TheIntroDB, when enabled
4. Chapter names that clearly match, such as "Opening"

Lookups against TheIntroDB use its v4 `/media` endpoint. It resolves TVDB, then TMDB, then IMDb IDs, and accepts a duration. Send the duration, because another cut shifts every marker. Reject results longer than the file, and cache both hits and misses.

The button appears when a segment begins and lasts for the segment or eight seconds, whichever is shorter; it returns with the controls. Each kind can be set to **Button**, **Automatic** or **Off**. Automatic skips show an Undo for five seconds.

**Mark Segment** in the player menu sets a start and end, for this file or the whole season.

## Next Episode

- Appears when credits begin, or 30 seconds before the end when no marker exists.
- Shows the next episode's still, title and a 10-second countdown. Stay cancels it.
- Resolves the next episode's version at 80%, preferring the same source and quality.
- If a scene follows the credits, the card shrinks and the countdown waits for the end.
- After three automatic episodes without input, asks whether to continue.
- At a season finale, offers the next season or a rating.

## Platform notes

- iOS needs the audio background mode for background audio and Picture in Picture.
- Local servers need the iOS local-network usage message and a transport-security exception limited to local networking.
- A sandboxed Mac app needs both network client and network server entitlements, because AetherEngine plays through a small internal server.
