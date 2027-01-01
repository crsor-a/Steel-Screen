# Player

## Engines

| Engine | Used for |
|---|---|
| AVPlayer | HLS, and MP4 or MOV with Apple-supported codecs |
| AetherEngine | MKV, WebM, styled or image subtitles, other codecs |

Both sit behind `PlaybackEngine`, so either can be replaced. AetherEngine is a good fit on paper (see [Decisions](decisions.md#5-aetherengine-beside-avplayer)) but young. Milestone 2 starts with a short trial of both engines on real files before any player UI is built.

If direct playback fails, try the other engine, then ask the source for a transcode, then show an error with other versions. Keep the position throughout.

## Interface

Reference: QuickTime Player on current macOS and iOS. Video fills the window, and the controls float near the bottom as separate pieces. Nothing sits over the middle of the picture. The interface is custom and the same for both engines.

### Controls

```text
( ↺  ▶  ↻ )  12:04 ██████░░░░░░░░░░░░ −38:51  ( ▤  💬  ••• )
```

The two islands are separate Liquid Glass capsules of equal height, never joined into one bar.

**The scrubber** is one thick rounded bar, as on Apple TV: played is solid white, the rest translucent gray. It has no knob, chapter gaps or other marks. It is 12 pt thick and grows to 20 pt while scrubbing, when both islands fade away.

Every button in the player is an icon with no visible label.

| Position | Contents |
|---|---|
| Leading island | Back 10 seconds, play/pause, forward 10 seconds |
| Between, with no glass behind it | Elapsed time, the scrubber, remaining time. Tap remaining to show the end time |
| Trailing island | Volume on Mac, Episodes or More Like This, captions, `•••` |

| Button | SF Symbol |
|---|---|
| Back / forward 10 seconds | `gobackward.10` / `goforward.10` |
| Play / pause | `play.fill` / `pause.fill` |
| Episodes | `rectangle.stack` |
| More Like This (movies) | `film.stack` |
| Captions | `captions.bubble` |
| More | `ellipsis` |
| Close | `xmark` |
| Picture in Picture | `pip.enter` |
| AirPlay | `airplay.video` |
| Volume (Mac) | `speaker.wave.2.fill` |

- Confirm each symbol in the SF Symbols app before use. The web uses the closest Lucide icons.
- Icons share one weight and optical size, with touch targets of at least 44 pt.
- Names still exist for VoiceOver and as tooltips when the pointer rests on a button.
- Words remain where an icon would be unclear: Skip Intro, Next Episode, time, scrubbing speed, and items inside menus, which pair an icon with text.
- iPhone landscape and wide windows use one line. In portrait and narrow windows, the scrubber takes its own line with the two islands beneath, at either side.
- Top corners hold separate glass buttons: Close leading; Picture in Picture and AirPlay trailing. Mac uses its normal window buttons, which hide with the controls.
- Title and "S3, E9 · Episode name" appear in small text above the bar at the leading side.
- On Mac, the volume button opens a small slider above it. iPhone uses its hardware buttons.
- Skip Intro and the Next Episode card float above the bar's trailing end.

Controls fade after three seconds. They stay while paused, scrubbing, in an open panel, under the pointer or with VoiceOver on. Tap the picture to show or hide them. Double-tap either side to move 10 seconds.

### Scrubbing

Dragging shows a preview image above the scrubber when one is available, with the target time. Video seeks on release.

Move up, away from the scrubber, for finer control. Small text at the top of the screen shows the current speed:

| Distance above the scrubber | Text | Movement |
|---|---|---|
| Under 60 pt | Full-speed scrubbing | 1× |
| 60–130 pt | Half-speed scrubbing | 0.5× |
| 130–200 pt | Quarter-speed scrubbing | 0.25× |
| Over 200 pt | Fine scrubbing | 0.1× |

- Changing speed never makes the position jump; only movement from there is scaled.
- On short screens, distances shrink so Fine stays reachable.
- A light haptic marks each speed change, and another marks the original position.
- On Mac and web, hold the scrubber and move the pointer up. Arrow keys give exact steps.
- Drag back near the start point to snap to it. On Mac, `Esc` cancels.
- VoiceOver adjusts the scrubber in 10-second steps.

### Episodes panel

The episode button opens a Liquid Glass panel from the trailing side. The video keeps playing beside or beneath it.

- The header is the season name with chevrons and opens the season menu. It stays in place while the list scrolls.
- Opens at the current episode, which is marked.
- Each row has a still, number, title, runtime, and a progress line or watched check. Hide Spoilers applies.
- Choosing an episode saves the current position and switches in place, keeping source, quality, audio and subtitle choices.
- On iPhone in portrait, the panel rises from the bottom instead.
- Close with the button, by swiping it away, tapping the video or pressing `Esc`.

### Movie panel

For a movie, the same button shows a different icon, is named **More Like This**, and opens the same panel with:

1. **Extras** from the source, then TMDB
2. **Trailers**
3. **More Like This**, based on this movie and your taste, with available titles first

Source extras play in the player and then offer to return to the movie. YouTube items pause the movie and open outside the app. Choosing another movie opens its title page; it does not replace what is playing without confirmation.

### Captions button

Opens a small glass menu: Off, available tracks grouped by language, Search Online, Choose File, **Caption Repair** and Style. The button carries a small mark when a repair is active or the track looks wrong. Nudging and tap to sync run in a compact strip above the controls, so the subtitles stay visible.

### More button

`•••` holds everything else, with the current value beside each item:

- **Source**, with [specs](sources.md#background-checks) for each
- **Quality:** Automatic, Original, or a bitrate limit when the source can convert
- **Audio** track
- **Speed:** 0.5× to 2×
- **Picture size:** Fit or Fill
- **Skip settings** and Mark Segment
- **Sleep timer:** time, or end of episode
- **Playback details:** engine, resolution, codec, bitrate and buffer
- **Go to title page**

Changing source or quality keeps the position. If the new version has a noticeably different length, show a notice, because its cut may differ.

### Look

- One glass level. Panels and menus do not stack glass on glass.
- White symbols without filled circles; the accent appears only on played progress.
- A faint shade behind the bar appears only over bright video.
- Reduced Transparency uses solid dark surfaces. Reduced Motion fades panels instead of sliding them.

### Keys

Space play or pause, `←` `→` 10 seconds, `⇧←` `⇧→` one second, `↑` `↓` volume, `F` full screen, `M` mute, `C` captions, `E` episodes, `S` skip, `N` next, `[` `]` nudge captions. System Now Playing and media keys work on Mac and iPhone.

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
