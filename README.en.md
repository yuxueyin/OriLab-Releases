[简体中文](README.md) · [English](README.en.md)

![OriLab for OriginOS — Control Center, Lock Screen and Notification Center](images/cover.png)

# OriLab for OriginOS

**[Download v1.0.1 · 8.83 MiB APK](https://github.com/yuxueyin/OriLab-Releases/releases/download/v1.0.1/OriLab-1.0.1-release.apk)**　[Changelog](CHANGELOG.en.md)　[Press kit](PROMO.md)　[Report an issue](https://github.com/yuxueyin/OriLab-Releases/issues)

Fit your favorite switches into a single tile, tuck battery temperature below the clock, and follow the next line of a song from the lock screen to Atomic Island. OriLab is an LSPosed module for vivo OriginOS. Pick the areas you want to change.

| Area | What you can do |
| --- | --- |
| [Control Center](images/01-control-center.png) | Group switches in a seven-in-one tile or swipe through pages. Choose a compact 2×1 or wide 4×1 player and read percentages inside brightness and volume sliders. |
| [Status bar](images/02-status-bar.png) | Show power draw and temperature below the time, stack notifications in two rows, and reorder or hide network indicators. |
| [Notification Center](images/03-notifications.png) | Place a glass clock over a photo, GIF or video. Add your city, current weather and temperature to the heading. |
| [Lock screen](images/04-lock-screen.png) | Choose a vinyl record, a record sleeve, a sliding disc or a floating cover with glowing frames. Switch to scrolling lyrics and add earbuds, weather or alarm widgets. |
| [Atomic Island](images/05-atomic-island.png) | Read the current line and the next one together. Keep an active island visible when the status bar disappears in views such as Recents. |

## Installation

Designed for **vivo OriginOS 7**. The APK requires Android 16 (API 36) or later and the module needs LSPosed with **libxposed API 102** support. Features vary by device, firmware and music app version.

> **Upgrading from a test build?** Version 1.0.1 uses a new release signing key. If Android reports a signature conflict, keep your current installation and record your settings first. Uninstalling clears local app data.

1. [Download the signed APK](https://github.com/yuxueyin/OriLab-Releases/releases/download/v1.0.1/OriLab-1.0.1-release.apk), install it and enable OriLab under Modules in LSPosed.
2. Select **System UI** (`com.android.systemui`) and **System UI Plugin** (`com.vivo.systemuiplugin`). Return to OriLab and open Scope on the home screen to check your selection.
3. For lyrics, also select **System Framework** and [your music player](CHANGELOG.en.md#players). For earbuds data, select **Connect Center** (`com.vivo.connbase.connectcenter`).
4. Enable the options you want under Features. Restart the scope when prompted. This requires root and briefly hides the status and navigation bars. Follow LSPosed’s reboot prompt for changes to System Framework.
5. Reopen your player and start a song. For lock screen lyrics, enable the music cover and lyrics options, then tap the upper-left corner of the expanded cover’s playback card.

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

Package `com.orilab` · Version `1.0.1 (101)` · [Repository copy](OriLab-1.0.1-release.apk) · [Release page](https://github.com/yuxueyin/OriLab-Releases/releases/tag/v1.0.1)

- APK SHA-256　`2d9eb0a2965abe2d9cf5ce8d6a0d2281b5f285da2e47948cc24060ad9e568b9e`
- Signing certificate SHA-256　`b00cdff0eede51147f5e9c136026896b7c291b10b4422abf56239d24a4824663`

## Contact and support

By **钰雪莹** · [GitHub](https://github.com/yuxueyin) · [Coolapk](https://www.coolapk.com/u/23341323) · QQ `1410484168`

When reporting a problem, include your device, firmware, LSPosed version, affected feature and reproduction steps. For lyrics, include your player and its version. Remove personal details from screenshots before posting.

[Credits and third-party notices](CREDITS.md)
