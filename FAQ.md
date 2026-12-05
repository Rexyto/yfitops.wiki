# FAQ

## How do I get an account?
There is no public sign-up. Contact the repository owner or the administrator of the server you want to use.

## I signed in and it asks me to change my password.
Accounts created or reset by an administrator come with a temporary password. You must set a new one (8 to 20 characters) before getting a normal session.

## Where are my personal statistics?
Regular users no longer have a personal statistics view. Statistics are reserved for the superadmin panel and for YFitops Wrapped. Achievements are still available.

## What is YFitops Wrapped and when can I see it?
It is a yearly video summary of your listening. It appears when the admin publishes it and you have data, and can be reopened from Settings > Wrapped while it is available. When it expires its yearly data is removed, but your historical total is kept.

## How do I sign in on my PC or TV without typing?
Open the login screen on the PC or Samsung TV to show a QR code. Scan it from Settings > Security in the Android app and approve the request within two minutes.

## The app shows a maintenance screen.
The server is in maintenance. Regular accounts are blocked until an administrator turns it off. If you only see a notice with a future date, the service is still available.

## My account is suspended.
Contact the address shown on the suspension screen. Suspending an account signs out all of its sessions.

## Can I postpone an update?
Patch updates on Android and PC are optional. Minor and major updates are mandatory.

## The shared playlist link does not open the app.
On Android the link tries App Links and an intent, and falls back to the web view. On PC the page launches the YFitops protocol, and Windows may ask for permission the first time.

## Spotify shows `spotify=error`.
The callback arrived but a server operation failed. The operator should check the server log for the entry that says the Spotify OAuth callback failed. Also confirm that `SERVER_URL` is your public HTTPS domain and that `SPOTIFY_REDIRECT_URI` matches the one registered in Spotify exactly.

## Spotify answers 403 when loading my playlists.
If the Spotify app is in development mode, your account must be added in Users Management in the Spotify Developer Dashboard, and the owner account needs Premium. Your playlists do not need to be public.

## What does "Others" mean in the platform metrics?
It groups traffic that could not be identified: older samples recorded before platform markers existed, direct requests to audio URLs, external tools or unknown clients. It is not a fourth YFitops app.

## Why was my CSV rejected?
The first row must match exactly one of the two accepted headers described in the [Admin Guide](Admin-Guide). Old headers are not accepted.

## Where is the API documentation?
In the repository: [API_DOCUMENTATION.md](https://github.com/Rexyto/yfitops/blob/main/API_DOCUMENTATION.md). It is written in Spanish. See [API Overview](API-Overview) for an English summary.
