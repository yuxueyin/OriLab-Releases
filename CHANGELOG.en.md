[Home](README.en.md) · [简体中文](CHANGELOG.md)

# OriLab changelog

## 1.0.1 · December 26, 2026

[Download the APK](https://github.com/yuxueyin/OriLab-Releases/releases/download/v1.0.1/OriLab-1.0.1-release.apk) · Version code 101 · Package `com.orilab`

This release brings together the changes made during the 0.1.0 test series. See [requirements and signing notes](README.en.md#installation) before installing.

### Control Center

- **Tile groups.** Fit frequently used switches into a 2×2 seven-in-one tile. Hold and drag to change the group, or hide labels for an icon-only view. Paged groups adapt to the tile size. Swipe between pages or expand the full list.
- **Resizable tiles.** Change tile width and height in edit mode. The media player rearranges artwork, titles and playback controls for compact, wide and other sizes. Preview, fine-tune and reset individual positions, sizes, text and corner radii.
- **Slider readouts.** Position percentages independently for brightness, volume and the volume-key popup. Choose contrasting colors across the fill line or gradients with up to eight colors. Compact and expanded popups share the same offset.
- **Header artwork.** Crop an image, set its dimensions and opacity, then fade the lower edge with blur. Text and buttons remain above the image.

### Status bar

- **Clock formats.** Nine presets cover seconds, weekdays, lunar dates, battery level, temperature and live power draw. Edit multiline formats, schedule layouts by time of day and set polling intervals for temperature and power.
- **Notification icons.** Use one or two rows. Adjust icon size, count, spacing and distance from the clock.
- **Order and visibility.** Preview both sides of the camera cutout. Move eligible icons between sides and adjust order, margins, vertical offsets and scale. Hide individual items in the top bar while keeping them in the expanded panels.

### Notification Center

- **Large clock.** Choose classic or personal system styles. Import separate fonts for time and date, then adjust formats, size, position, spacing and color.
- **Clock backgrounds.** Import a photo, GIF, video or motion photo with embedded video up to 128 MB. Motion plays silently on a loop. Drag and pinch to crop, adjust card position and corners, and choose a glass or solid clock.
- **Two-part heading.** Style the main and right-hand text separately. Mix time, date, emoji, city, weather icons and temperature. Tap examples to insert formatting tokens. Weather fields stay blank when vivo Weather has no data.
- **Less clutter.** Hide the stock heading or AI shortcut. The AI shortcut setting works independently of the large clock.

### Lock screen and always-on display

- **Four cover styles.** Vinyl spins during playback and lifts the tonearm on pause. Sleeve leaves a rotating record partially exposed. Sliding Disc extends during playback and retracts on pause. The floating player surrounds the artwork with two glowing frames.
- **Artwork and clock.** Adjust colors, rotation speed, glow and the layered clock layout. Optionally hide the unlock icon.
- **Scrolling lyrics.** Enable the cover and lyrics, then tap the upper-left corner of the expanded playback card. Multiple lines follow playback, leaving space for incoming notifications.
- **Full-screen AOD.** Keep lyrics advancing and retain the selected view as the display changes state. Optional cover animation may increase battery use.
- **Widgets.** Choose phone battery, earbuds battery, UV index, temperature or an alarm for three positions. Connected earbuds can temporarily take the rightmost slot. The previous widget returns on disconnect.

### Atomic Island

- **Lyrics.** Show the next line, song title or artist on the second row. Options include timed word highlighting, a rising glow, instrumental countdown, line transitions and timing adjustment in milliseconds.
- **Music capsule.** Choose artwork colors, a blurred backdrop, waveforms, spectrum bars and a progress outline. Set size, alignment and opacity for each row.
- **Independent visibility.** Keep an active island visible when the status bar disappears in views such as Recents.

### Home and settings

- Check module connection, enabled features, selected apps and device information on the dashboard. Scope lists all selected apps with icons and flags missing core entries.
- Follow the system theme or choose light or dark mode, dynamic colors and one of three dark styles. The floating navigation bar responds to taps and swipes.
- The About screen features day and night mountain scenes, an animated cube, author contacts and credits. Home icons animate continuously.

### Fixes and refinements

- Restored grouped tiles on first load and removed excess space in the landscape layout. Fixed clipped previews and accidental notification shade gestures while paging.
- Corrected tight spacing between icon rows and a brief clock flash when pulling down the shade with the time hidden.
- Improved clock background cropping, corner stability and slider settling. Reduced overlap between Atomic Island and the expanding header.
- Fixed a crash when switching clock layers and reduced flicker and overlap when moving between the lock screen clock, artwork and lyrics.
- Reduced flicker in timed highlights and improved lyric synchronization during playback and on the always-on display.
- Fixed an overly bright navigation bar in dark mode and incomplete scope counts. Restarting the scope now checks that System UI recovers.

### Package changes

Version 1.0.1 introduces a new release signing key, R8 obfuscation and resource shrinking. Android may reject an in-place update from a differently signed test build. Keep your existing installation and record your settings before making changes.

<a id="players"></a>

### Music players and scope

The APK includes 14 player adapters. Select System Framework and only the players you use. Word highlighting depends on the player version and timing data available for each track.

| Player | Package in LSPosed |
| --- | --- |
| Apple Music | `com.apple.android.music` |
| 波点音乐 · Bodian | `cn.wenyu.bodian` |
| 酷狗音乐 · Kugou | `com.kugou.android` |
| 酷狗音乐概念版 · Kugou Lite | `com.kugou.android.lite` |
| 汽水音乐 · Soda Music | `com.luna.music` |
| Poweramp | `com.maxmpz.audioplayer` |
| 咪咕音乐 · Migu Music | `cmccwm.mobilemusic` |
| 小米音乐 · Mi Music | `com.miui.player` |
| 酷我音乐 · Kuwo | `cn.kuwo.player` |
| 酷我音乐车机版 · Kuwo Car | `cn.kuwo.kwmusiccar` |
| 网易云音乐 · NetEase Cloud Music | `com.netease.cloudmusic` |
| QQ 音乐 · QQ Music | `com.tencent.qqmusic` |
| Salt Player | `com.salt.music` |
| Spotify | `com.spotify.music` |

[Installation](README.en.md#installation) · [Posters and press kit](PROMO.md)
