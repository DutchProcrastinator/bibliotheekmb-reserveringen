# AGENTS.md — bibliotheekmb-reserveringen

Python CLI (`bin/bibliotheekmb`, single file, stdlib + Playwright) for bibliotheekmb.nl (Wise OPAC): reservations, loans, search, wishlist, alerts via Telegram.

## Cold start
- Read `HANDOFF.md`, `TASKS.md`, `DECISIONS.md` before exploring or editing. Do not scan the whole repo; it is one script plus `systemd/` and `bin/deploy`.

## How it works
- A headless Chromium logs in; `session()` yields `api(path, method, body)` that calls the site's own `/restapi/...` JSON API with the headers the app uses.
- To find an endpoint: load the site's JS bundles through Playwright and grep for `restapi/`. Probe read-only GETs first.
- Credentials: `~/.config/bibliotheekmb/credentials` (BIB_USER, BIB_PASS), never in the repo (`*.json` is gitignored too).
- Availability: `catGroup` 0 = own branch, 1 = other branches (`avail_ring`).

## Conventions
- User-facing output and command names are Dutch; code and docs English. Commands: `cmd_<name>` plus an entry in `COMMANDS`, the subparsers and the dispatch dict.
- Write actions (reserve, cancel, renew) get `--dry-run` where possible. Test them live with a throwaway title and cancel it straight away.
- Keep README's command table in sync with the CLI. License: GPL-3.0-or-later.
- Keep this file under 60 lines.

## Verify
- `.venv/bin/python bin/bibliotheekmb boetes` (login works), `... reserveringen`, `... controle`.
- Back-to-back logins sometimes time out ("Timed out waiting for login"): wait a few seconds and retry.

## Deploy
- `bin/deploy` copies to the LXC (`/opt/bibliotheekmb`, root@192.168.0.42) and enables the timers: `bibliotheekmb` (reservations, hourly), `-interesse` (hourly), `-controle` (08:00 and 17:00). Services needing a login must set `BIB_CREDENTIALS=/etc/bibliotheekmb/credentials`.

## Git
- Small commits after verified changes; push to `main` without asking.
