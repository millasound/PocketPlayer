# RetroAmp

A tiny, lightweight music player for **Mac** and **Windows**, with a compact player, equalizer and playlist layout in a modern dark style.

- Plays MP3, WAV, AIFF, M4A/AAC, ALAC and FLAC (Windows also plays OGG and Opus)
- Make as many playlists as you like: add songs, drag to reorder, rename, delete
- Rename songs inside the app without touching the files on disk
- 10-band equalizer with presets, plus a live spectrum display
- Volume, left/right balance, shuffle and repeat
- Space bar plays and pauses
- Your playlists are saved automatically

## Download

Get the latest version from the **[Releases](../../releases/latest)** page:

| Computer | File |
|---|---|
| Mac (Apple Silicon and Intel, macOS 15 or newer) | `RetroAmp-x.y.z-Mac.dmg` |
| Windows 10/11 (64-bit) | `RetroAmp-x.y.z-Windows.exe` |

### Mac install
1. Open the DMG and drag **RetroAmp** into **Applications**.
2. Open it once. macOS will say it can't be opened, because the app isn't from the App Store.
3. Go to **System Settings → Privacy & Security**, scroll down and click **Open Anyway**. You only do this once.

### Windows
The EXE runs on its own, with no installer. Windows may show a blue **"Windows protected your PC"** screen, because the app isn't signed. Click **More info → Run anyway**.

## Using it
- Click **+** next to the playlist name, or drag songs and folders into the playlist.
- Click the playlist name to switch playlists or to create, rename and delete them.
- The magnifying glass searches the playlist; **⋯** has sorting, removing and M3U export.
- The sliders icon at the top opens the sound settings: on/off, presets, gain, balance and a 10-band equalizer.
- Double-click a song to play it. Right-click a song to rename it or remove it.
- **Space** plays and pauses. ⌘← / ⌘→ (Ctrl on Windows) go to the previous and next song.

## Building from source
The source is attached to each release as `RetroAmp-x.y.z-source.zip`.
- **Mac:** `./build.sh` (needs Xcode command-line tools), then `./make_dmg.sh`
- **Windows build:** `./build_windows.sh` (needs Node.js; uses Electron)

Built with the help of [Claude](https://claude.ai). Inspired by the classic skinned media players of the late 90s; not affiliated with any of them.
