# iPod Duo

A click wheel music player inspired by the last-generation iPod Classic, made for the iPhone Duo. It works in any modern browser.

- Plays your own audio files (MP3, AAC/M4A, FLAC, WAV, AIFF). They stay in the browser on your device.
- Works as a Spotify remote: browse playlists, liked songs, albums, artists and recently played, and control playback in the Spotify app.
- Installs to the iOS home screen and opens offline.
- Unfolded (or on any wide screen) it becomes a 2007-style iTunes window: source list with Spotify and playlists, Cover Flow, a striped song list, and an iPod Duo device page with a capacity bar.
- iPod Classic extras: Cover Flow, quick scroll by letter, On-The-Go (hold the center button on a song), Search with the wheel alphabet, star ratings, backlight dimming, Sleep (hold Play/Pause), Brick, Music Quiz, Stopwatch and a clock.
- Anodized aluminium finish with tilt-reactive reflections (Settings › Tilt Reflections).

## Add to the iPhone home screen

1. Open the site in Safari.
2. Tap Share, then **Add to Home Screen**.

Connect Spotify from the home screen app itself, not from Safari. The two keep separate storage.

## Connect Spotify

You need Spotify Premium.

1. In the player, go to **Spotify › Connect Spotify…** and copy the Redirect URI it shows.
2. On the [Spotify developer dashboard](https://developer.spotify.com/dashboard), create an app, tick **Web API**, and add that Redirect URI.
3. Paste the app's Client ID into the player and sign in.

You can also put the Client ID into `SPOTIFY_CLIENT_ID` near the top of the Spotify section in `index.html`. The player then skips asking for it.

## Files

- `index.html`: the whole player
- `manifest.webmanifest`, `icons/`: home screen app name and icons
- `sw.js`: offline support
