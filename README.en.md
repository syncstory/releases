# SYNCSTORY

A desktop app for DJs who work with Rekordbox: library analysis, tags and genres, track energy, set builder, Automix and cue points.

![SYNCSTORY: tagging track energy](assets/energia.png)

[![Download for Windows](https://img.shields.io/badge/Download%20for-Windows-FF7448?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/syncstory/releases/releases/latest)
[![Download for macOS](https://img.shields.io/badge/Download%20for-macOS-FF7448?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/syncstory/releases/releases/latest)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-buy%20me%20a%20coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/amoll)

The source code is private; this repository publishes the finished builds. Beta. The app interface is in Polish. [Polska wersja](README.md)

## What it does

- **Tags and genres.** The app analyses audio and suggests genres and tags. Accept them one by one or all at once instead of clicking every track.
- **Energy 1–5.** It learns from your own ratings and proposes an energy level for unrated tracks.
- **Colours and roles.** Tracks get roles (Opener, Peak Energy, Finisher and more) saved as Rekordbox colours.
- **Phrase-based cue points.** Cue suggestions from a scheme you can edit, with phrases shown on the waveform.
- **Set Builder.** Build a set on a canvas; the app scores transitions, harmony, energy arc and genre consistency.
- **Automix.** A mix of selected tracks joined on phrases.

## Screenshots

| | |
| --- | --- |
| ![Library](assets/biblioteka.png) | ![Tags](assets/tagi.png) |
| ![Cue points](assets/cue-points.png) | ![Set analysis](assets/analiza-setu.png) |

![Start screen](assets/ekran-startowy.png)

## Requirements

- Rekordbox 6 or 7 (the app reads and writes its library).
- Windows 10 or newer (64-bit), or a Mac with Apple Silicon (M1 or newer). Intel Macs are not supported yet.
- A music library on a local disk.

## Download

Get the latest version from [Releases](https://github.com/syncstory/releases/releases/latest).

| System | File |
| --- | --- |
| Windows | `SYNCSTORY-Setup-<version>.exe` |
| macOS (Apple Silicon) | `SYNCSTORY-<version>-arm64.dmg` |

The app requires signing in with a Google account.

## Install on Windows

1. Download the `.exe` and run it.
2. The installer does the rest. Later versions update automatically.

## Install on macOS (not signed by Apple)

The app is not signed with an Apple certificate, so macOS blocks it the first time.

1. Open the `.dmg` and drag SYNCSTORY into **Applications**.
2. In Applications, right-click (or Control-click) SYNCSTORY and choose **Open**.
3. Confirm **Open** in the warning dialog. You only do this once.

If macOS still refuses, open **System Settings → Privacy & Security** and click **Open Anyway** next to SYNCSTORY.

### Updates on macOS

On macOS the app does not update itself. When a newer version exists it shows a bar with a **Download new version** button. Download the `.dmg` and install it the same way: drag the app to Applications and replace the old one.

## Keeping your Rekordbox library safe

- The app **does not write to the Rekordbox database right away**. All changes (tags, colours, energy, cue points, playlists) wait in the app's memory.
- They reach Rekordbox only when you click **"Save to Rekordbox"**, after a list of differences and your consent.
- Rekordbox must be closed while saving, and the app makes a **backup of the database** (master.db) in your chosen backup folder.
- Still, make your own backup before first use, especially with a large collection.

## Privacy

- Your music stays on your computer. Audio analysis runs locally.
- Anonymous statistics are optional and turned on in Settings (Account). They contain no e-mail or file paths. AI suggestion corrections include track title and artist, audio features and a sound fingerprint.

## FAQ

**Windows says "Windows protected your PC".** The installer is not code-signed yet. Click **More info**, then **Run anyway**.

**macOS blocks the app.** See "Install on macOS" above: right-click → Open.

**I do not see the changes in Rekordbox.** They arrive only after "Save to Rekordbox". Close Rekordbox before saving and reopen it afterwards.

## Support the project

SYNCSTORY is free and built by one person in their spare time. If it saves you time building sets, you can buy me a coffee.

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-buy%20me%20a%20coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/amoll)

## Reporting bugs

Open an issue in [Issues](https://github.com/syncstory/releases/issues/new) with the app version, your system, what you did and what happened, and a screenshot if possible. Please do not attach your Rekordbox database or music files.
