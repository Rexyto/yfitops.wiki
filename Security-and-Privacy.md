# Security and Privacy

## Accounts

* Accounts are created by the server operator. There is no public sign-up.
* New passwords must be 8 to 20 characters long and follow the existing composition rules.
* Mobile tokens expire after 30 days and carry a credentials version so sessions can be revoked.
* The web session cookie is `HttpOnly` with `SameSite=Lax` and lasts 3 days. Always serve YFitops over HTTPS.

## Sessions and QR login

* PC and Samsung TV can sign in with a QR code. The request expires in two minutes and the Android app shows the device name so you can approve or reject it explicitly.
* Android Settings > Security lists active sessions and lets you sign out other devices. The current session is labeled and cannot be revoked from itself. Revoked sessions are hidden.

## Location

Location is optional and off by default. When enabled, Android asks for foreground permission and shares rounded coordinates only. The IP address is never sent to geolocation services. Turning it off deletes the last stored location for that session.

## Suspended accounts

Suspended accounts see a suspension screen with the configured contact address and all their sessions are revoked.

## Spotify

* Authorization uses OAuth with PKCE.
* Only read access to private and collaborative playlists is requested. No profile or email access.
* Refresh tokens are encrypted in MySQL.
* Imported playlists are created as private or updated in YFitops. Your Spotify playlists do not need to be made public.

## Account deletion

Deleting an account removes its playlists, favorites, play history, statistics, achievements, profile, sessions, collaborations, the song links it created and the covers that are no longer referenced. The privacy policy page explains this and uses the contact address configured by the operator.

## Data retention for Wrapped

When Wrapped expires, the server deletes precompiled videos, cache metadata, shared summaries and yearly listening statistics. The cleanup runs on startup and every hour. The historical listening total is never deleted.

## Reporting a problem

Contact the repository owner or open an issue in the [repository](https://github.com/Rexyto/yfitops/issues). Please do not post tokens, passwords or API keys.
