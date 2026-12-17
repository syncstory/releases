[Polski](README.md) · **English**

# SYNCSTORY

A free (beta) app for DJs who use Rekordbox: a map of your library, tags, track energy and cue points, then set building and a finished mix. The app interface is currently in Polish.

![SYNCSTORY: library map by genre and energy](docs/kolekcja.png)

[![Download for Windows](https://img.shields.io/badge/Download%20for-Windows-FF7448?style=for-the-badge)](https://github.com/syncstory/releases/releases/latest)
[![Download for macOS](https://img.shields.io/badge/Download%20for-macOS-FF7448?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/syncstory/releases/releases/latest)

## What you get

- **See what is in your collection.** The start screen is a cluster map: genres, subgenres, and the tracks in them by energy or emotion. Click a cluster and start a set from it in one step.
- **Know what is missing.** The app points out gaps in your library and collects them into a digging list.
- **A tagged library without clicking through every track.** The app suggests genres and tags; you accept or correct them, playlist by playlist, from the keyboard if you like.
- **Energy 1–5 for every track**, calculated by the app and tuned to your own ratings.
- **Cue points on phrases.** It detects sections such as groove, build and drop and suggests where to put cues.
- **Buduj historię (Build a story).** Arrange your set on a canvas. Live analysis flags jumps in tempo, key and energy and suggests tracks to swap in.
- **Buduj mix (Build a mix).** Turn a playlist or a finished set into a mix with transitions, edit it on a timeline and export it to WAV or MP3 for SoundCloud or YouTube.

## Screenshots

| | |
| --- | --- |
| ![Library](docs/biblioteka.png) Library | ![Tag suggestions](docs/tagi.png) Tag suggestions |
| ![Track energy](docs/energia.png) Track energy | ![Cue points and phrases](docs/cue-points.png) Cue points and phrases |
| ![Build a story, with live analysis](docs/historia.png) Build a story, with live analysis | ![Build a mix](docs/mix.png) Build a mix |

## Requirements

- Rekordbox 6 or 7
- Windows 10 or 11 (64-bit), or a Mac with Apple Silicon (M1 or newer; Intel Macs are not supported)
- The installer is about 220 MB; the installed app needs more
- A Google account to sign in

## Installation

Get the latest version from [Releases](https://github.com/syncstory/releases/releases/latest).

**Windows:** download and run `SYNCSTORY-Setup-<version>.exe`. If you see "Windows protected your PC", click **More info**, then **Run anyway**.

**macOS:** the app is not signed with an Apple certificate.

1. Open the `.dmg` and drag SYNCSTORY to **Applications**.
2. Right-click (or Control-click) SYNCSTORY and choose **Open**, then confirm **Open**.
3. If macOS still refuses, go to **System Settings → Privacy & Security** and click **Open Anyway**.

On macOS the app does not update itself. When a new version is out it shows a download button; install the new `.dmg` over the old app.

## Is my library safe?

- By default SYNCSTORY writes to Rekordbox **only after you click "Zapisz do Rekordboxa"** (Save to Rekordbox). Saving on app start or quit can be enabled in Settings.
- The app **backs up the database** before writing. Backups are available in Settings.
- **Rekordbox must be closed** while changes are being written.
- This is a beta. Before first use, make your own backup too: in Rekordbox, **File → Library → Backup Library**.

## Privacy

- Your music files stay on your computer and audio analysis runs locally.
- The account (Google sign-in), license and account settings are handled by the SYNCSTORY server.
- Statistics are sent **only with your consent**, given separately for app usage and for "AI corrections". They contain no email or file paths. **AI corrections include the track title and artist, its audio features and an audio fingerprint.**
- If you connect the Assistant to an external AI service, the conversation and the library data needed to answer are sent to that service.

## Support SYNCSTORY

SYNCSTORY is free and made by one person after hours. If it saves you time, buy me a coffee.

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/amoll)

## Bug reports

Open an [issue](https://github.com/syncstory/releases/issues/new) with the app version, your system, what you did and what happened. Issues are public: do not attach your Rekordbox database, music files or personal data.
