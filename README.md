# DROP — Temporary Content Sharing

Share a piece of text through a unique link that expires after a set
time, after a maximum number of views, or when you delete it.
An optional password can protect a drop.

## Status

Folder structure only. No code runs yet — the backend is being
built step by step, one milestone at a time.

## Planned stack

- Backend: Go, chi router, PostgreSQL, pgx (raw SQL, no ORM)
- Frontend (final stage): React, Vite, Tailwind CSS
- Testing: Go tests, Bruno/Postman for manual API checks

## Project layout

- `cmd/api/` — the server program's starting point (later)
- `internal/` — private application code (later)
- `migrations/` — database SQL files (later)
- `web/` — React frontend (later)
- `docs/` — project notes