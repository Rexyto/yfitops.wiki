# Changelog

Latest versions: Android 1.6.7, PC 1.5.7 (Windows and Linux), Samsung Smart TV 1.4.1.

## Android 1.6.7, PC 1.5.7 and TV 1.4.1

* Wrapped videos end with an 8-second summary card with the cover and details of the most played song, top 5 songs and genres, minutes listened and main genre. Old MP4s are regenerated when the video is requested again.
* Shared links publish Open Graph and Twitter metadata from the server and show the same card as a PNG thumbnail. No database or app changes are needed.
* When Wrapped expires, the server deletes its precompiled videos, cache metadata, shared summaries and yearly listening statistics. Cleanup runs on startup and every hour, and yearly data stops increasing once availability ends.
* The historical listening total is untouched. The admin user card shows both historical hours and hours listened during the current Wrapped year.
* Regular users no longer have personal statistics on mobile, PC, TV or web. The view is reserved for the superadmin panel and Wrapped. Achievements remain, and the personal API routes answer 403.
* Cancelling a publication and deleting precompiled videos now ask for confirmation with YFitops dialogs instead of browser alerts.
* Samsung TV is updated in code only, without a build.

## Android 1.6.6 and PC 1.5.6

* Wrapped is immersive on mobile and PC. Android hides system bars, tabs and the mini player, and Back exits. On PC the side navigation, top bar and player are hidden, and Escape goes back.
* App music is paused before the MP4 plays and restored when the viewer closes. Touch scene jumps and native end controls were removed to avoid desynchronization.
* Video rendering is now H.264 Baseline at 30 fps with AAC, still 720x1280, with one render at a time.
* At the end only **Share** and **Download** appear. Android saves the MP4 to the gallery with explicit permission, and PC downloads the file.
* The admin page can cancel the schedule, which blocks Wrapped and its shared links, deletes precompiled MP4s and stops precompilation. Saving a new schedule reactivates it.
* Clearer availability messages when the chosen days exceed the limit.
* New migration `2026-12-04-wrapped-release-cancellation.sql` and the new route `DELETE /web/admin/wrapped/release`.

## Android 1.6.5 and PC 1.5.5

* Better contrast for the Wrapped notice on Android.
* Tap the right edge of the Android video to go forward a scene and the left edge to go back, without losing audio sync.
* Android caches the MP4 privately and PC keeps it in memory while the viewer is open. The server keeps the MP4 in a private cache until Wrapped expires.
* Android, PC and public links show real build and download progress by phase.
* The render keeps 720x1280 and uses FFmpeg ultrafast at 20 fps.

## Android 1.6.4 and PC 1.5.4

* The Wrapped panel returns `503 DATABASE_UNAVAILABLE` when MySQL does not respond. The MySQL pool has limited connection time and queue size.
* Android removes the duplicated update button, and the main button also reports when an update is available.
* PC stops showing automatic remote-playback query errors in the player bar.
* Maintenance appears when active or when a notice with a future date exists. A past notice no longer shows.

## YFitops Wrapped

* Usernames always start with a capital letter.
* Covers load through several Linux-compatible paths.
* Background music is chosen per scene: ambient for the first two, the most played song for scenes 3 and 4, and another song of the main genre from the genres scene. Generation fails with an explicit error instead of producing a silent segment.
* New transitions (circle, slide, zoom, wipe, blur and spin), and all visible branding is YFitops Wrapped.
* Play counts use the full word «reproducciones» instead of an x.
* Wrapped is no longer in the main navigation. A notice appears once per account and year, and the video can be reopened from Settings > Wrapped while available.
* The admin panel schedules publication, sets availability and generates demo MP4s with real progress.
* New migrations `2026-12-01-user-wrapped.sql` and `2026-12-02-wrapped-availability.sql`.

## Web panel

* Accounts without YFitops Creators permission get contact instructions with a direct request link.
* Password reset, Creator grant or revoke and suspend or reactivate use YFitops dialogs.

## Android 1.6.2 and PC 1.5.2

* PC installer download shows speed, time remaining and a real progress bar.
* The PC playlist overview is removed. Playlists stay reachable from Home and the sidebar, and the detail view no longer has a Back button.
* PC and Samsung TV login QR codes carry the YFitops logo.
* Android Security shows active sessions and hides revoked ones.

## Android 1.6.1 and PC 1.5.1

* Search no longer has a manual sync button. Song menus can share a song.
* Radio shows when it is preparing a song and which track is playing, and the mini player shows a loading state.
* QR approval shows «Aceptando…» and confirms inside YFitops. The current session shows as the current phone and cannot be revoked.
* The server marks the current session and rejects revoking it. On PC a `401` during playback sync signs out, while temporary errors do not.
* Simplified centered PC login card.

## Android 1.6.0, PC 1.5.0 and TV 1.4.0

**Security and access**

* QR login for PC and Samsung TV, approved from Android. Requests expire in two minutes.
* Android Settings > Security to scan requests and manage sessions.
* Optional location with rounded coordinates, and nothing sent to IP geolocation services.
* Suspended accounts see a suspension screen and their sessions are revoked.
* New passwords must be 8 to 20 characters.

**Maintenance and administration**

* Maintenance mode controls with reason and scheduled notices, and separate actions to disable the active mode or cancel a scheduled notice.
* Suspend or reactivate accounts, and grant or revoke YFitops Creators.
* Account deletion removes all associated data.

**Music and playlists**

* YFitops Creators uploads, with an optional cover converted to WebP.
* Share individual songs by link.
* Playlist edit conflicts answer `409 PLAYLIST_EDIT_CONFLICT`.
* Android home screen widget, offline download rules and PC global shortcuts.
* Playback transfer between mobile devices reuses the existing playback sessions.

**Updates**

* Patch updates are optional on Android and PC. Minor and major updates are mandatory.
* Android icons are drawn as SVG vectors and the mini player is hidden when there is no valid song.
* Superadmin accounts can use the apps during maintenance.
* Audio downloads are classified by platform with a `yfitops_client` marker.

## Android 1.5.0 and PC 1.4.0

* PC gets a Spotify-inspired desktop layout with top bar, sidebar library and a queue panel.
* Android fixes the crash on launch caused by the Radio controls being outside `MusicProvider`.
* Radio moves into Search as a **Music** card. Navigation becomes Home, Search, Your library, Profile and Create.
* Genres, global library search by genre and the genre admin tools.
* Radio on PC, Android and Samsung TV.
* Cross-device playback control and transfer.
* Shared and collaborative playlists.
* Spotify import with OAuth and PKCE.
* Smart playlists, health checks, request IDs and a public status API.
