[简体中文](README.md) · [English](README.en.md)

![OriLab for OriginOS — Control Center, Lock Screen and Notification Center](images/cover.png)

# OriLab for OriginOS

**[Download v1.0.3 · 9.36 MiB APK](https://github.com/yuxueyin/OriLab-Releases/releases/download/v1.0.3/OriLab-1.0.3-release.apk)**　[Changelog](CHANGELOG.en.md)　[Press kit](PROMO.md)　[Report an issue](https://github.com/yuxueyin/OriLab-Releases/issues)

Fit your favorite switches into a single tile, tuck battery temperature below the clock, fill active 2×1 tiles edge to edge, and follow lyrics with dynamic seekbar styles from the lock screen to Atomic Island. OriLab is an LSPosed module for vivo OriginOS across seven customizable areas.

| Area | What you can do |
| --- | --- |
| [Control Center](images/01-control-center.png) | Group switches in seven-in-one or paged tiles, resize tiles and media cards, enable full-fill 2×1 tiles, inset slider progress fills with concentric corners, tune tile corners and gradient mask colors, and add slider percentages or header artwork. |
| [Status bar](images/02-status-bar.png) | Show power draw and temperature below the time, stack notifications in two rows, and reorder or hide network indicators. |
| [Notification Center](images/03-notifications.png) | Place a glass clock over a photo, GIF or video, add your city, current weather and temperature to the heading, and sync custom media seekbar styles. |
| [Lock screen](images/04-lock-screen.png) | Choose a vinyl record, record sleeve, sliding disc or floating player. Extend glass styling to both time and date, personalize lock screen lyrics with presets and artwork-matched glow, and add earbuds, weather or alarm widgets. |
| Home & Recents | Customize launcher grid presets, resize home icons and folders by dragging their handle, adjust Recents card corners, hide header items or the clear button, and long-press a recent card to open its app info. |
| [Atomic Island](images/05-atomic-island.png) | Read dual-line lyrics with NetEase word-level upgrade and line-timed sweep progress, add live lyrics and a synced spectrum to the expanded music card, pick from 7 dynamically colored seekbar styles, and keep active islands visible independently. |
| System Settings | Replace the OriginOS OTA card in About phone with video, live photo, image or GIF, and hide the floating rotation suggestion button. |

## Installation

Designed for **vivo OriginOS 7**. The APK requires Android 16 (API 36) or later and the module needs LSPosed with **libxposed API 102** support. Features vary by device, firmware and music app version.

> **Upgrading?** Version 1.0.3 uses the same release signing key as 1.0.1 and updates in place while preserving your settings. If updating from an older differently signed test build, record your settings first.

1. [Download the signed APK](https://github.com/yuxueyin/OriLab-Releases/releases/download/v1.0.3/OriLab-1.0.3-release.apk), install it and enable OriLab in LSPosed.
2. Select the target system packages and [music players](CHANGELOG.en.md#players) you need, then check your scope status on the OriLab home dashboard.
3. Turn on desired options under Features. The top-right restart menu supports per-area scope restarts (System UI, System UI & Connect Center, Launcher, System Settings, or all scopes).
4. For lock screen lyrics, enable the music cover and lyrics options, then tap the upper-left corner of the expanded cover’s playback card.

## Gallery

Select a poster to see it at full size. The original artwork is in Chinese.

<p align="center">
<a href="images/01-control-center.png"><img src="images/01-control-center.png" width="31%" alt="Control Center"></a>
<a href="images/02-status-bar.png"><img src="images/02-status-bar.png" width="31%" alt="Status bar"></a>
<a href="images/03-notifications.png"><img src="images/03-notifications.png" width="31%" alt="Notification Center"></a>
<a href="images/04-lock-screen.png"><img src="images/04-lock-screen.png" width="31%" alt="Lock screen"></a>
<a href="images/05-atomic-island.png"><img src="images/05-atomic-island.png" width="31%" alt="Atomic Island"></a>
</p>

## Verify the download

Package `com.orilab` · Version `1.0.3 (103)` · [Repository copy](OriLab-1.0.3-release.apk) · [Release page](https://github.com/yuxueyin/OriLab-Releases/releases/tag/v1.0.3)

- APK SHA-256　`d9a88d5a559e00e4acd6af03d48121f1c1d8bd2168a3f5c630a6068086427715`
- Signing certificate SHA-256　`b00cdff0eede51147f5e9c136026896b7c291b10b4422abf56239d24a4824663`

## Contact and support

By **钰雪莹** · [GitHub](https://github.com/yuxueyin) · [Coolapk](https://www.coolapk.com/u/23341323) · QQ `1410484168`

When reporting a problem, include your device, firmware, LSPosed version, affected feature and reproduction steps. For lyrics, include your player and its version. Remove personal details from screenshots before posting.

[Credits and third-party notices](CREDITS.md)
