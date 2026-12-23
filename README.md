# OnlyMusic

<h2 align="center">Download</h2>

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=app.spotrobotics.onlymusic">
    <img src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" width="300" alt="Get it on Google Play" />
  </a>
</p>

<p align="center">
  <img src="LOGO.png" width="180" alt="OnlyMusic icon" />
</p>

<p align="center">
  A light music player for Android that plays the music stored on your own phone. Inspired by Winamp: the controls sit at the top, and the track list fills the rest of the screen.
</p>

<p align="center">
  No ads, no tracking, no account, no internet access. OnlyMusic only reads the music folders you pick.
</p>

<p align="center">
  <a href="https://spotrobotics.app/onlymusic/">Presentation page</a>
  &nbsp;|&nbsp;
  <a href="https://play.google.com/store/apps/details?id=app.spotrobotics.onlymusic">Download</a>
  &nbsp;|&nbsp;
  <a href="https://spotrobotics.app/support/">Support</a>
</p>

<table align="center">
  <tr>
    <td><img src="screenshots/01_main.jpg" width="140" alt="Player and track list" /></td>
    <td><img src="screenshots/02_library.jpg" width="140" alt="Library" /></td>
    <td><img src="screenshots/03_folders.jpg" width="140" alt="Music folders" /></td>
    <td><img src="screenshots/04_settings.jpg" width="140" alt="Settings" /></td>
    <td><img src="screenshots/05_about.jpg" width="140" alt="About" /></td>
  </tr>
</table>

## Features

- **Music folders** - pick the folders with your music through the Android folder picker. OnlyMusic reads them into the library in folder order, shows the list right away while it reads, and can watch the folders for new files. The folder button at the top of the player opens Music folders, where you add or remove folders. A file reached through two picked folders (one inside the other) shows up only once.
- **Player** - misty sound wave with drifting golden light and notes, raised controls, play/pause, stop, previous/next, shuffle, repeat (all or one), seek bar with a large target time while dragging. The track list shows a small cover next to each track number.
- **Playback with the screen off** - controls in the notification, on the lock screen, on headphones and in the car. Pauses for calls and when headphones disconnect, can resume when they connect, remembers the queue and position.
- **Android Auto** - browse Library, Playlists and Favorites on the car screen and pick a track; it plays with the rest of its list. The lists show each track's cover (the OnlyMusic wave picture for tracks without one), and the current queue can be opened while music is playing.
- **Gapless playback and crossfade** (2 to 8 seconds).
- **Library** - tracks, artists, albums and folders, sorting, A-Z index, track info, favorites.
- **Playlists** - create, rename in place, drag to reorder, undo delete; automatic Recently added and Favorites.
- **Search** - titles, artists, albums and file names, with filters and recent searches.
- **Settings** - accent color, sound wave style (Flowing, Calm, Off), skip short files, subfolders, headphone behavior.
- **Languages** - English, Polish, Spanish, Portuguese (Brazil), Hindi, Indonesian, Russian, French, German, Turkish and Japanese. Picked in the side menu under Language, or follows the phone's language.

## Privacy

- No `INTERNET` permission: it is removed from the manifest, including anything a library might add.
- No storage or microphone permission. Folders are opened through the system folder picker with a persisted read grant.
- The sound wave is computed from the decoded audio inside the player, not from the microphone.
- No cloud backup of app data. Library, playlists and settings stay on the device.

## Requirements

- Android 8.0 (API 26) or newer.
- Built with compileSdk / targetSdk 36, JDK 17+ (tested with JDK 21), Gradle 8.14.3 (wrapper included).

## Building

```
gradlew assembleDebug
```

The debug APK lands in `app/build/outputs/apk/debug/`.

Release builds are signed with a key described in `keystore.properties` next to `settings.gradle.kts`. The file and the keystore are kept off the repository (`.gitignore`):

```
storeFile=path/to/upload-key.jks
storePassword=...
keyAlias=...
keyPassword=...
```

```
gradlew bundleRelease
```

## Project structure

- `app/src/main/java/app/onlymusic/data` - folders, library, playlists, settings (JSON files and SharedPreferences, no database library).
- `app/src/main/java/app/onlymusic/playback` - background playback service (Media3), connection to the screen, audio level tap for the wave.
- `app/src/main/java/app/onlymusic/ui` - Jetpack Compose screens and components.
- `app/src/main/res/font` - Inter, cut down to Latin with Polish letters.

## Open-source components

Inter typeface (SIL Open Font License 1.1), Jetpack Compose and AndroidX, Media3, Kotlin and kotlinx.coroutines, Guava (Apache License 2.0). Full license texts are shown in the app under About > Open-source licenses.

## Copyright

© 2026 Tomasz Pieczara. All rights reserved. The source code, assets, and documentation of this app are the property of the developer. Copying, modifying, redistributing, or selling all or part of the code, in source or compiled form, without the developer's written consent is prohibited.

## Changelog

### v0.1.5 - 2026-12-23 (versionCode 16)
- Shuffle and repeat are remembered: they stay as you left them after the app or the phone restarts.
- Playing a track, Play all or Play (also picking a track in Android Auto) keeps shuffle as it is. Shuffle all still turns it on.

### v0.1.4 - 2026-11-13 (versionCode 15)
- About: the Privacy policy tile now links to the full privacy policy on spotrobotics.app.

### v0.1.3 - 2026-11-13 (versionCode 14)
- OnlyMusic now speaks 11 languages: English, Polish, Spanish, Portuguese (Brazil), Hindi, Indonesian, Russian, French, German, Turkish and Japanese.
- New Language item in the side menu, under Settings. Pick a language, or keep Phone language (the default) to follow the phone. The texts change at once and the music keeps playing.

### v0.1.2 - 2026-11-03 (versionCode 13)
- Android Auto: browse Library, Playlists and Favorites on the car screen and pick a track; it plays with the rest of its list. The current queue can be opened in the car while music is playing.
- The car lists show each track's cover. Tracks without a cover show the OnlyMusic wave picture.

### v0.1.1 - 2026-10-29 (versionCode 12)
- The track list on the main screen is tighter: less space between tracks, under the player and above the first track, so more tracks fit on the screen. Covers and text keep their size.

### v0.1.0 - 2026-10-29 (versionCode 11)
- Smoother start: the track list opens right on the playing track instead of scrolling to it, and it no longer flashes empty before your queue loads.
- Checking your folders at start runs quietly in the background. The progress bar shows only when there are new or changed files to read.
- Release build: the app file is about 2 MB instead of 11.5 MB and runs faster. It is signed with a new key, so remove the previous OnlyMusic before installing and pick your music folders again.

### v0.0.10 - 2026-10-26 (versionCode 10)
- The track list on the main screen shows a small cover next to each track number. Tracks without a cover keep the space empty, so the titles stay in line.

### v0.0.9 - 2026-10-26 (versionCode 9)
- SpotAmp is now called OnlyMusic: new name on the home screen, in the app and in the notification. It installs as a new app, so pick your music folders again.

### v0.0.8 - 2026-10-26 (versionCode 8)
- The folder icon on the main screen now opens Music folders, where you can see your folders, remove one or add another.
- A file inside two picked folders (one folder inside the other) shows up only once in the Library. Tracks that leave the Library also leave the main list; the track that is playing stays until the next one starts.
- The track length next to the seek bar is as bright as the current time.

### v0.0.7 - 2026-10-25 (versionCode 7)
- With the player folded up, the sound wave sits higher, closer to the track title.
- The build number in About is now plain digits.

### v0.0.6 - 2026-10-25 (versionCode 6)
- A small triangle in the bottom right corner of the player folds it up: the sound wave moves behind the title, seek bar and buttons, and the track list gets more room. Tap it again to unfold. SpotAmp remembers your choice.
- After you drag the seek bar and lift your finger, the knob stays where you left it instead of briefly jumping back.
- The large seek time and the track title now fade into each other smoothly.

### v0.0.5 - 2026-10-23 (versionCode 5)
- While you drag the seek bar, a large target time replaces the track title in the middle of the player, so you can see exactly where you will land, even in hour-long recordings. The time next to the bar follows your finger too.

### v0.0.4 - 2026-10-23 (versionCode 4)
- Seeking now reaches the whole track: long tracks and recordings can be moved to any point, not only the first minutes.
- The A-Z index in the Library always jumps within the current list, also after adding a folder or changing the sort order.

### v0.0.3 - 2026-10-23 (versionCode 3)
- After you pick a music folder, the player opens with the track list right away, in the same order as the files in the folder. Tracks appear while the folder is still being read, ready to play.
- A thin progress bar under the list name shows how much of the folder has been read.
- Folders are read faster: several files at a time.
- Every new folder you add goes to the end of the list.
- New folder button with a plus at the top of the player: add another music folder in one tap.
- The side menu now holds Settings and About; the Settings button left the top bar.

### v0.0.2 - 2026-10-23 (versionCode 2)
- Side menu (top left): Close app, and the About screen with rating on Google Play, updates, version, contact, privacy policy, terms of service, support form, copyright and open-source licenses.
- With the sound wave set to Off, the wave band is removed and the track list gets the extra room.
- Lock screen and notification: tracks without their own cover show the SpotAmp wave with golden light and notes.
- Richer app icon with depth, gloss and a gold note.

### v0.0.1 - 2026-10-23 (versionCode 1)
- First version of SpotAmp: a light player for music stored on your phone, inspired by Winamp. Controls at the top, the track list fills the rest of the screen.
- Music folders: pick the folders with your music; SpotAmp reads them into the library and can watch them for new files.
- Player: misty sound wave with drifting light and notes, raised controls, shuffle, repeat (all or one), stop, crossfade and gapless playback.
- Plays with the screen off, with controls in the notification, on the lock screen, on headphones and in the car. Pauses for calls and when headphones disconnect, and remembers where you stopped.
- Library with tracks, artists, albums and folders; playlists with drag to reorder; Recently added and Favorites; search with filters and recent searches.
- No ads, no tracking, no account, no internet access: SpotAmp only reads the folders you pick.
