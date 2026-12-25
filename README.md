<div align="center">
  <img src="assets/app-logo.jpg" alt="VdC Entertainment logo" width="200" />
  <h1>VdC Entertainment</h1>
  <p><strong>One media client for your own servers.</strong><br />
  Jellyfin Video &middot; Jellyfin Music &middot; Audiobookshelf &middot; Books &middot; Seerr<br />
  Android &middot; Android TV &middot; Windows Desktop &middot; Samsung Tizen TV</p>
</div>

for suggestions or info mail: vdcstudios@outlook.com
---

## What is VdC Entertainment?

VdC Entertainment is a clean, standalone all-in-one media client. It brings your Jellyfin video library, Jellyfin music, Audiobookshelf audiobooks, e-books and comics, and Seerr requests into one app family. Each platform has a UI made for its device: touch on phones and tablets, D-pad on TV, mouse and keyboard on Windows, and a remote on Tizen TV.

## Platforms

| Platform | Folder | Built with |
| --- | --- | --- |
| Android phone and tablet | `app/android` | Kotlin, Jetpack Compose |
| Android TV | `app/tv` | Kotlin, Compose |
| Windows Desktop | `app/desktop` | Kotlin, Compose Desktop, libmpv |
| Samsung Tizen TV | `web` | TypeScript, Vite, AVPlay and HTML5 engines |

## Built-in features

### Jellyfin Video

- Movies, series, seasons and episodes
- Collections and "More like this"
- Continue watching, Next Up and an Up Next card
- Automatic next episode playback (seamless)
- Trailers (Tizen TV)
- Subtitles: embedded and external, plus subtitle download (Tizen TV)
- Saved audio and subtitle choice for each account (Tizen TV)
- Auto skip for intros, recaps, previews and credits, using Jellyfin or Intro Skipper segments (Tizen TV)
- Fit or fill the screen mode for aspect ratio (Tizen TV)
- Hero banner on Home: off, swipeable images, or video
- Picture-in-picture (Android)
- Preferred audio and subtitle languages

### Jellyfin Music

- Albums, artists, tracks and playlists
- Lyrics view, online lyrics search, download and upload
- 10-band equalizer with presets
- Background audio with a queue
- Shuffle and repeat
- Sleep timer (Tizen TV)
- Upload music to Jellyfin (Android)
- Offline music downloads (Android, Windows Desktop)

### Audiobookshelf (Android, Android TV, Windows Desktop)

- Audiobooks with chapters
- Playback speed control
- Sleep timer
- Progress sync with the server
- Offline audiobook downloads

### Books (Android, Android TV, Windows Desktop)

- E-book reader (EPUB)
- Comic reader
- Offline e-book and comic downloads

### Seerr

- Connect to your Seerr server
- Search and request movies and TV shows
- Requests list with request status
- Request dialog with season selection on Tizen TV
- Optional Seerr artwork on request cards

### Profiles and accounts

- Multiple saved accounts, each with its own server address and token
- Profile picker with avatars and display names
- Jellyfin and Audiobookshelf sessions stay separate, so one login never overwrites the other
- Edit profile name and avatar

### Home and library

- Dynamic Home tabs and rows that come from the repository data layer, not from fixed UI code
- Configurable Home rows: show or hide
- Custom tabs with their own rows
- Server-wide layout support, in the style of Jellyfin Custom Tabs and KefinTweaks
- Watch Paths: guided watch orders for collections and franchises, with themes, stops and emblems, a Home row and a dedicated screen
- Library browse with search
- Filters: genre and watched state
- Sort: title, date added, rating and year, ascending or descending
- Favorites, watchlist ("Add to list") and watched state
- Offline mode with a clear banner and downloaded media

### TV and remote (Tizen TV)

- D-pad navigation with clear focus
- Focus and scroll memory: Home and Library return to the same item, row and position
- Remote media keys: play/pause, forward and rewind
- Screensaver after 5, 10 or 15 minutes idle, or off
- Back on the Home tab closes the app cleanly
- Fast start from cached Home data

### Windows Desktop

- Mouse wheel, keyboard navigation and Back handling
- libmpv video engine
- Desktop layout with library and offline Home

### Tizen TV under the hood

- AVPlay engine for certified playback and HTML5 engine for direct play
- Legacy fixes for Tizen 6.0 (Chromium 76)
- Included Seerr proxy script that keeps the session cookie and adds the XSRF header

### Shared architecture

- Kotlin Multiplatform shared core: data, model, network, playback and session
- Shared feature modules: books, login, media, music, player, requests and settings
- Separate API clients for Jellyfin, Audiobookshelf and Seerr
- Decoupled video engines behind one abstraction: Media3 and MPV on Android TV and phone, libmpv on Windows, AVPlay and HTML5 on Tizen
- Shared background audio for Jellyfin Music and Audiobookshelf
- Shared audio focus: starting video pauses music or an audiobook, and the reverse
- Form-factor aware UI: touch on phone and tablet, D-pad on TV, mouse and keyboard on Windows

## VdC Studios

<div align="center">
  <img src="assets/vdcstudios-logo.png" alt="VdC Studios logo" width="380" />
  <p>VdC Entertainment is a <strong>VdC Studios</strong> project.</p>
</div>
