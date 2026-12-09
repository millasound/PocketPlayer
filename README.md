# PocketPlayer

A tiny, pocket-sized music player for **Mac** and **Windows**: one compact dark window with a player, an equalizer and your playlists.

<p align="center">
  <img src="screenshots/pocketplayer.png" width="300" alt="PocketPlayer, the small player with the sound panel and a playlist">
</p>
<p align="center">
  <img src="screenshots/pocketplayer-big-view.png" width="760" alt="PocketPlayer big view: player on the left, playlist with format, size and length on the right">
  <br><sub>The big view</sub>
</p>

- Plays MP3, WAV, AIFF, M4A/AAC, ALAC and FLAC (Windows also plays OGG and Opus)
- Make as many playlists as you like: add songs, drag to reorder, rename, delete
- Rename songs inside the app without touching the files on disk
- 10-band equalizer with presets, plus a live spectrum display
- Volume, left/right balance, shuffle and repeat
- Small player by default, or a big view with the playlist beside the player
- Skip back or ahead 10 seconds; hover the seek bar to see the time
- Mix songs on your computer with links to songs on Dropbox, Google Drive or OneDrive
- Space bar plays and pauses
- Your playlists are saved automatically

## Download

Get the latest version from the **[Releases](../../releases/latest)** page:

| Computer | File |
|---|---|
| Mac (Apple Silicon and Intel, macOS 15 or newer) | `PocketPlayer-x.y.z-Mac.dmg` |
| Windows 10/11 (64-bit) | `PocketPlayer-x.y.z-Windows.exe` |

### Mac install
1. Open the DMG. In the window that appears, **drag PocketPlayer onto the Applications folder**.
   Don't double-click PocketPlayer inside the DMG window: it has to be copied to Applications first.
2. Open **PocketPlayer** from your **Applications** folder. macOS will say it can't be opened, because the app isn't from the App Store.
3. Go to **System Settings → Privacy & Security**, scroll down and click **Open Anyway**. You only do this once.
4. You can eject the PocketPlayer disk (and delete the DMG) afterwards.

### Windows
The EXE runs on its own, with no installer. Windows may show a blue **"Windows protected your PC"** screen, because the app isn't signed. Click **More info → Run anyway**.

## Using it
- Click **+** next to the playlist name, or drag songs and folders into the playlist.
- Click the playlist name to switch playlists or to create, rename and delete them.
- The magnifying glass searches the playlist; **⋯** has sorting, removing and M3U export.
- The sliders icon at the top opens the sound settings: on/off, presets, gain, balance and a 10-band equalizer.
- Double-click a song to play it. Right-click a song to rename it or remove it.
- The expand button at the top (⌃⌘F on Mac, F11 on Windows) opens the big view: player on the left, playlist on the right with format, size and length, and a full-width seek bar. Click it again for the small player.
- **↺10 / ↻10** skip back or ahead 10 seconds; so do the **← / →** arrow keys.
- Hover over the seek bar to see the time at that spot.
- **+ → Add Link…** adds a song from a share link (Dropbox, Google Drive, OneDrive, or any direct link to an MP3, WAV or similar file). It's named after the file, you can rename it, and it's saved on your computer after the first play so the equalizer works. If the file is deleted or unshared, the song turns red and PocketPlayer offers to remove it. Music sites like SoundCloud or Spotify aren't supported.
- **Space** plays and pauses. ⌘← / ⌘→ (Ctrl on Windows) go to the previous and next song.

## Building from source
The source is attached to each release as `PocketPlayer-x.y.z-source.zip`.
- **Mac:** `./build.sh` (needs Xcode command-line tools), then `./make_dmg.sh`
- **Windows build:** `./build_windows.sh` (needs Node.js; uses Electron)

Built with the help of [Claude](https://claude.ai).
