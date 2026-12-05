# Features

## Library and search

* One global music library shared by every platform.
* Search for songs, artists and genres on web, PC and Android. Song searches also match the genre.
* Genres are stored per song and can be edited by the superadmin without touching the MP3 file or its ID3 tags.
* Exact title matches are ranked first, and songs are prioritized over artists.
* Android keeps a local search history of up to 10 queries and playable songs.

## Playlists

* Playlists are virtual and belong to the user account, built on top of the global library. Favorites, profile, shared playlists and play history follow the account.
* **Songs you like** is a private virtual playlist.
* Smart playlists support combinable rules, ordering and limits.
* Sharing a playlist creates an independent private copy for each user and link.
* Collaborative invites use a different link and add the user to the original playlist with read or edit permission. Changes sync across clients.
* Edits are versioned: if another session saved first, the server answers with a conflict and the latest version, so nothing is overwritten silently.
* Individual songs can also be shared by link.
* Playlist shuffle keeps a no-repeat cycle and starts a new mix when it ends. Sequential mode loops back to the start without stopping the music.

## Playback

* **Radio** on PC, Android and Samsung TV: the server returns a random song from the global library, avoids repeating the current one and clients preload the next.
* **Cross-device control**: Android and PC show which device is playing. You can change song, pause or resume from the other device, or transfer playback keeping the song and the approximate position. Playback state expires after two minutes.
* The Android native queue keeps only the next three tracks for fast play, pause and skip, and media controls stay available on the lock screen.
* Android includes a home screen widget with the current track, session and connection state, and playback controls.

## Offline and downloads

* Android offline downloads can be limited to Wi-Fi, capped per playlist and set to save new tracks of downloaded playlists automatically.
* PC offers download rules and global playback shortcuts.
* Downloaded installers show speed, remaining time and a progress bar on PC.

## Spotify import

* Link a Spotify account with OAuth and PKCE from web, mobile and PC.
* Imported playlists are created as private or updated in YFitops.
* Only read access to private and collaborative playlists is requested. No profile or email data is requested or stored.

## YFitops Wrapped

* A yearly video summary with your most played song, top 5 songs and genres, minutes listened and main genre, ending with a summary card.
* Immersive viewer on Android and PC, with Share and Download actions at the end.
* Shared links publish Open Graph and Twitter metadata with the summary card as a preview image.
* Wrapped is published on a schedule set by the admin. When it expires, the yearly statistics, videos and shared summaries are cleaned up, while the historical listening total is kept.

## Achievements and statistics

* Achievements are available for every user.
* Personal statistics are reserved for the superadmin panel and Wrapped. Regular users no longer have a personal statistics view, and the personal statistics API routes answer 403.

## YFitops Creators

* Authorized accounts can upload audio with title, artists and genre. An optional cover is converted to WebP and processed songs enter the global library.
* Accounts without permission see instructions to contact an administrator.

## Accounts and sessions

* QR login for PC and Samsung TV, approved from the Android app.
* Session list and remote sign-out in Android Settings > Security.
* Optional location sharing, off by default.
* Account suspension and maintenance mode with clear screens in every app.

## Administration

* Songs, covers, accounts, temporary passwords, performance metrics, playlists and sync tools in one panel. See the [Admin Guide](Admin-Guide).
* Public status API with availability and incident history, plus separate liveness and readiness health checks.
