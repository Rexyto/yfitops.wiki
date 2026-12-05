# Getting Started (server operators)

This page is for people who run their own YFitops server. If you only want to use the apps, see [Platforms and Downloads](Platforms-and-Downloads).

## Requirements

* Node.js 18 or newer
* MySQL
* FFmpeg (used for audio tags and Wrapped video rendering)
* A public HTTPS domain for production

## New installation

1. Clone the repository.
2. Install the server dependencies inside the `servidor` folder.
3. Create your configuration from the example file shipped in the repository and fill in your values.
4. Import `servidor/schema.sql` into an **empty** database. The server does not run this file automatically, and you must not run it on an existing database.
5. Start the server as described in `README.md`.

## Existing installation

1. Back up your database.
2. Update the code.
3. Start the server. Pending incremental migrations are applied automatically on boot and never replace existing data.

To apply them before starting:

```bash
cd servidor && npm run db:migrate
```

On PowerShell run the two commands on separate lines:

```powershell
Set-Location servidor
npm run db:migrate
```

A fresh install that already imported `schema.sql` does not need to run `db:migrate`.

## Important settings

| Setting | What it does |
|---|---|
| `SERVER_URL` | Where the Spotify flow returns to the web app. Use your public HTTPS domain in production and `localhost` only for local development. |
| `SPOTIFY_REDIRECT_URI` | Must match exactly the callback URI registered in the Spotify Developer Dashboard. |
| `CONTACTO` | Contact address shown in the privacy policy, suspension screens and the YFitops Creators request page. Set your own administrator address. |

## Creating accounts

There are no public registration endpoints. The administrator creates accounts from the panel and receives a temporary password that is shown only once. On first login the user must set a new password. New passwords must be 8 to 20 characters long.

## Music library

Place MP3 files in the library folder. New files are indexed automatically with a file watcher that waits for writes to finish, groups events and processes at most four files at a time, so large uploads do not overload the server.

## Health checks

| Route | Purpose |
|---|---|
| `GET /health/live` | The process is running |
| `GET /health/ready` | The server and its dependencies are ready |
| `GET /status/public` | Public availability and incident history |
