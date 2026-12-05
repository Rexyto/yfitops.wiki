# Admin Guide

The superadmin console is available at `/panel-admin`. Logging in always opens the personal space (`/home`), even for superadmins, and each console section has its own URL so links and reloads keep the view.

| Section | URL |
|---|---|
| Overview | `/panel-admin` |
| Playlists | `/panel-admin/playlists` |
| Statistics | `/panel-admin/estadisticas` |
| Users | `/panel-admin/usuarios` |
| APIs | `/panel-admin/apis` |
| Achievements | `/panel-admin/logros` |
| Versions | `/panel-admin/versiones` |
| Notices | `/panel-admin/avisos` |
| Tasks | `/panel-admin/tareas` |

## Users

* Create accounts and reset passwords. Temporary passwords are shown only once.
* Suspend or reactivate accounts. Suspending revokes existing sessions.
* Grant or revoke the YFitops Creators permission.
* Delete accounts. This removes playlists, favorites, history, statistics, achievements, profile, collaborations, sessions, song links and associated covers. You cannot delete the account of your own active session.
* Each user card shows the historical listening hours and the hours listened during the current Wrapped year, plus top artist, genre, playlist and song, plays, streak, achievements and favorites count.

## Songs and playlists

* Edit title, artist, album and genre. Changing title, artist or album updates the ID3 tags and renames the file to `artist - title.mp3` (or `title.mp3`), adding a suffix instead of overwriting. Filenames, URLs and playlist references are updated too.
* Changing only the genre does not rename the MP3 or touch its tags.
* Download any playlist as a CSV with artist, MP3 filename and genres, in list order.

## Tasks

Long-running tasks report progress and conflicts, and can be paused, resumed and stopped without reverting changes already applied.

### Global update CSV

The first row must be exactly one of these headers, with columns separated by semicolons:

```
nombreantiguo;nombrenuevo;generoantiguo;generonuevo;eliminar
```

```
generoantiguo;generonuevo
```

The first format renames songs, updates genres and deletes songs. The second unifies genre aliases across all songs and playlist references. Old headers are not accepted. IDs are kept and covers are deleted only when no longer referenced.

### Link a playlist to a user

1. Go to Admin panel > Tasks.
2. Upload a UTF-8 CSV with the headers `canciones;artistas`, separated by semicolons.
3. Type a playlist name and choose the user.
4. Click **Comprobar CSV** to check the file.
5. Review the matches and the rows that will be skipped.
6. Click **Vincular playlist**. At least one unique match is required.

Matching uses normalized song and artist. Unresolved rows are skipped and you are told how many were added and how many were skipped. A private virtual playlist is created without duplicating files.

### Complete missing covers

Searches covers only for songs without an image and updates their references. It pauses automatically if a provider answers with a rate limit (HTTP 429 or 403) so you can resume later.

## Wrapped

* Schedule the publication date and time and choose the availability (minimum 5 days, never beyond January 1 of the following year).
* Generate a demo MP4 for a chosen account. A demo only creates a temporary video: it does not publish the summary or change statistics. The panel shows real render progress, elapsed time and status.
* **Cancel the schedule** to block Wrapped and its shared links, delete precompiled MP4s and stop automatic and manual precompilation. Saving a new schedule reactivates it.
* Confirmations use YFitops dialogs, not browser alerts.

## Maintenance

* Turn maintenance on or off, add a reason and schedule a notice.
* A future date only warns users. The service stays available until you activate the mode.
* A notice in the past neither activates maintenance nor keeps showing.
* Superadmin accounts can still sign in and use the web and apps during maintenance.

## Metrics

Audio downloads are classified by platform using an explicit `yfitops_client` marker (or the `X-YFitops-Client` header), with User-Agent detection as a fallback. Browser requests count as **Web panel**. **Others** can mean older traffic recorded before platform markers existed, direct requests to an audio URL, external tools or clients whose User-Agent cannot be identified. It does not mean there is another YFitops app. Historical samples are not reclassified.
