<div align="center">

<img src="assets/icon.png" width="112" alt="Lyrenne">

# Lyrenne for Android

**YouTube Music with the lyrics up front, made for the hardware other players ignore.**

[![Latest release](https://img.shields.io/github/v/release/Doctordefector/Lyrenne-Android?style=flat-square&color=A37C43&label=release)](https://github.com/Doctordefector/Lyrenne-Android/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Doctordefector/Lyrenne-Android/total?style=flat-square&color=4A3819)](https://github.com/Doctordefector/Lyrenne-Android/releases)
[![License](https://img.shields.io/badge/license-GPL--3.0-2A2622?style=flat-square)](LICENSE)
[![Android 8+](https://img.shields.io/badge/Android-8.0%2B-2A2622?style=flat-square)](#install)

<a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/Doctordefector/Lyrenne-Android">
  <img src="https://raw.githubusercontent.com/ImranR98/Obtainium/main/assets/graphics/badge_obtainium.png" height="64" alt="Get it on Obtainium">
</a>
&nbsp;
<a href="https://github.com/Doctordefector/Lyrenne-Android/releases/latest">
  <img src="assets/badge-apk.svg" height="64" alt="Download the APK">
</a>

</div>

<br>

<p align="center">
  <img src="assets/home.png" width="24%" alt="Home">
  <img src="assets/player.png" width="24%" alt="Now playing">
  <img src="assets/lyrics.png" width="24%" alt="Lyrics">
  <img src="assets/settings.png" width="24%" alt="Settings">
</p>

## Why Lyrenne

- **Lyrics first.** Live lyrics sit right under the cover, and full screen they light up word by
  word when the song has word timing. Lyrics come from BetterLyrics, LrcLib and KuGou, with plain
  lyrics as a last resort.
- **The room takes the cover's colours.** Behind the player a slow, dark backdrop drifts in the
  album art's hues. Lyrenne picks the brightness, so text always reads.
- **Familiar where it counts.** Home, Search and Library at the bottom, a mini player, swipe up
  for the player. Nothing to learn.
- **Your YouTube Music account.** Sign in once to play everything, see your likes, playlists,
  albums and artists, and get your own home feed.
- **Mix.** One tap builds a fresh queue: songs you love that need a spin, and songs you have
  never heard. Familiar, Balanced or Discover.
- **Equalizer** with presets or your own curve, **lyrics on the lock screen** (Android 16),
  **status bar lyrics** for rooted phones, and a **Quick Settings** tile.

## Made for unusual hardware

<p align="center">
  <img src="assets/deck.png" width="70%" alt="The deck on a dual-screen handheld's bottom screen">
</p>

**Dual-screen handhelds** (AYN Thor, AYANEO Pocket DS, Retroid Pocket Duo and the Retroid
dual-screen add-on). Tap the screen icon and Lyrenne moves to the other screen as a deck: now
playing with live lyrics, full lyrics, a big control pad with its own volume, the queue and a
visualiser. It never takes the controller from the game on the other screen, and the game's
sound keeps playing.

**Nothing phones.** The Glyph lights play along like keys: bass, mids and highs each strike their
own zone with a quick click and release, one at a time, and a long note holds. On the Phone (3)
the matrix shows the cover pulsing with the beat inside a progress ring, and Lyrenne is a Glyph
Toy too.

**Foldables** (Honor Magic V6 and similar). Unfolded, your music is on the left and the player on
the right, split at the hinge. Half folded on a table, lyrics stand above the hinge and the
controls lie below it.

**Landscape and big screens.** Handheld top screens and tablets get a side rail and a side-by-side
player instead of a stretched phone layout.

## Install

**With Obtainium (recommended).** Tap the badge above, or add
`https://github.com/Doctordefector/Lyrenne-Android` in [Obtainium](https://github.com/ImranR98/Obtainium).
It installs Lyrenne and keeps it updated.

**By hand.** Download `Lyrenne-x.y.z.apk` from the
[latest release](https://github.com/Doctordefector/Lyrenne-Android/releases/latest) and open it.
Android asks once to allow installing from your browser or file manager.

**Updates.** Lyrenne also checks this page itself: Settings, Updates. Every release is signed with
the same key and Android refuses an update that is not, and each APK ships with a SHA-256 file.

Requires Android 8.0 or newer.

## Source and building

Lyrenne for Android lives on the
[`android` branch of Lyrenne](https://github.com/Doctordefector/Lyrenne/tree/android), next to the
desktop app it shares code with. Its plan and design notes are in `android/README.md` and
`design/LYRENNE_LOOK.md` there.

```sh
git clone -b android https://github.com/Doctordefector/Lyrenne
cd Lyrenne
LYRENNE_ANDROID=1 ./gradlew :android:assembleDebug
```

Releases are built and signed by this repository's
[release workflow](.github/workflows/release.yml) from that branch.

## Also by Lyrenne

- [Lyrenne for Windows, macOS and Linux](https://github.com/Doctordefector/Lyrenne): the desktop
  player, with a game overlay, OBS overlay and phone remote.
- [Lyrenne VR](https://github.com/Doctordefector/Lyrenne-VR): a wrist player for SteamVR.

## Credits

Lyrenne talks to YouTube Music and the lyrics providers through modules originally written by
the [Metrolist](https://github.com/MetrolistGroup/Metrolist) contributors, used under GPL-3.0.
Lyrenne is an independent project and is not affiliated with Metrolist, Google or YouTube.

Typeface: [Plus Jakarta Sans](https://github.com/tokotype/PlusJakartaSans) (SIL Open Font License).

## License

[GPL-3.0](LICENSE). Made by Andre with love.
