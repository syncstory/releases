[Polski](README.md) · **English**

# SYNCSTORY

A free (beta) app for DJs who use Rekordbox: library analysis, tags and genres, track energy, a set builder, Automix and cue points. The app interface is currently in Polish.

![SYNCSTORY: track energy](docs/energia.png)

[![Download for Windows](https://img.shields.io/badge/Download%20for-Windows-FF7448?style=for-the-badge)](https://github.com/syncstory/releases/releases/latest)
[![Download for macOS](https://img.shields.io/badge/Download%20for-macOS-FF7448?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/syncstory/releases/releases/latest)

## What you get

- **A tagged library without clicking through every track.** The app suggests genres and tags; you accept or correct them.
- **Energy 1–5 for every track**, calculated by the app and tuned to your own ratings.
- **Cue points on phrases.** It detects sections such as groove, build and drop and suggests where to put cues.
- **A set that flows.** Set Builder scores transitions, harmony, tempo and the energy arc, and tells you what to improve.
- **A quick mix preview.** Automix turns a playlist into a set you can listen to and edit.
- **An overview of your collection.** Genres, BPM, energy and an energy map on one screen.

## Screenshots

| | |
| --- | --- |
| ![Your collection](docs/kolekcja.png) Your collection | ![Library](docs/biblioteka.png) Library |
| ![Tag suggestions](docs/tagi.png) Tag suggestions | ![Cue points and phrases](docs/cue-points.png) Cue points and phrases |
| ![Set analysis](docs/analiza-setu.png) Set analysis | |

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
