# API Overview

This page summarizes the YFitops API. The complete reference is in [API_DOCUMENTATION.md](https://github.com/Rexyto/yfitops/blob/main/API_DOCUMENTATION.md) (written in Spanish).

## Base URL

Use the HTTPS URL of your installation. `http://localhost:6666` is only a local example.

```
https://your-server.example
```

## Prefixes and authentication

Each platform has its own authentication. Tokens from `/api`, `/pc` and `/web` are not interchangeable.

| Platform | Prefix | Method | Header or cookie |
|---|---|---|---|
| Mobile | `/api/` | JWT Bearer | `Authorization: Bearer <token>` |
| PC | `/pc/` | JWT Bearer or cookie | `Authorization: Bearer <token>` or cookie `pc_token` |
| Web | `/web/` | Cookie | Cookie `web_token` (3 days) |
| Bot | `/bot/` | API key | `X-Bot-Key: <key>` |

There are no public registration endpoints. Login routes authenticate accounts created by the operator.

## Quick example

```bash
BASE_URL="https://your-server.example"

curl -i "$BASE_URL/api/login" \
  -H 'Content-Type: application/json' \
  -d '{"username":"user","password":"password"}'

curl -i "$BASE_URL/api/songs?search=artist" \
  -H 'Authorization: Bearer <token-returned-by-login>'
```

If login answers `{ "mustChangePassword": true }`, no session is issued. The client must complete the mandatory password change on its platform endpoint.

## Conventions

* JSON bodies are UTF-8 and limited to 100 KiB. `application/x-www-form-urlencoded` is not parsed.
* File uploads use `multipart/form-data`.
* Every response includes `X-Request-Id`.
* Errors share one shape and never include stack traces:

```json
{ "error": "safe message", "code": "MACHINE_CODE", "message": "safe message", "requestId": "uuid" }
```

* `url` and `coverUrl` values are relative paths. Resolve them against the base URL.
* Static media routes (`/canciones/:file`, `/portadas/:file`, `/playlist/:folder/:file`, `/downloads/:file`) do not require a token.
* Unknown routes under `/api`, `/pc`, `/web` and `/bot` return a normalized JSON error.

## Main groups

| Group | Examples |
|---|---|
| Global | `GET /health`, `GET /health/live`, `GET /health/ready`, `GET /status/public` |
| Songs | `GET /api/songs`, `GET /api/radio/next`, `GET /api/mysongs` |
| Favorites | `GET /api/favorites`, `POST /api/favorites/:id` |
| Playlists | `GET /api/playlists`, `POST /api/playlists`, share and collaborator routes |
| Spotify | `GET /api/spotify/status`, `POST /api/spotify/import` |
| Playback sync | Multi-device state and control routes |
| Achievements | `GET /api/achievements` |
| Wrapped | `GET /{api\|pc\|web}/wrapped/:year` |
| Sessions and QR | QR login, device sessions, maintenance and Creators |
| Bot | `GET /bot/songs`, `GET /bot/playlists`, `GET /bot/playlists/shared/:token`, `GET /bot/random-playlist`, `POST /bot/sync`, `GET /bot/stats` |

`/api`, `/pc` and `/web` expose equivalent endpoints for their platform. Personal statistics routes answer `403` for regular users.

## Rate limiting

Limiters protect the API from abuse. Heartbeat routes and the general `/api` and `/pc` routes add a `warning` field to the response when a user approaches the limit, before a real `429` block. Handle `429` using the `Retry-After` header.

## Playlist edit conflicts

Playlist edits send a revision. If another session saved first, the server answers `409 PLAYLIST_EDIT_CONFLICT` with the latest version.

## Maintenance and suspension

During maintenance, regular accounts receive `503 SERVICE_MAINTENANCE`. Suspended accounts are shown a suspension screen and their sessions are revoked.
