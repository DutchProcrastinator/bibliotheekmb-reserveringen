# HANDOFF.md

## Completed
- 2026-12-18: `find_hold` matches `title (author)` as listed, NFC + quote normalization (annuleer failed on a pasted title with ë).

- Added commands: `reserveer`, `annuleer`, `ophaalplek`, `pauzeer`, `boetes`, `historie`, `verlanglijst`, `controle` (all in `bin/bibliotheekmb`).
- `zoek` availability fixed: `hier aanwezig` = own branch only (catGroup 0), `elders aanwezig` = other branches.
- Added `systemd/bibliotheekmb-controle.{service,timer}` (08:00 and 17:00) and deployed everything to the LXC with `bin/deploy`; controle ran once there (baseline set).
- Tested live: reserve, ophaalplek, annuleer (throwaway title, cancelled), boetes, historie, verlanglijst, controle.
- Added `AGENTS.md`, `CLAUDE.md`, `TASKS.md`, `DECISIONS.md`; README command table updated.

## Current State
- Clean tree on `main`, pushed. 4 reservations active.
- `pauzeer` does not work at this library (ignored by the site); it reports that.
- `thuis` and `verleng` still only tested with mocked data (nothing was on loan).
- `controle --notify` via real Telegram only runs on the LXC; not yet seen delivering a message.
- Back-to-back logins occasionally time out; retry after a few seconds.

## Next Step
- When a book is on loan: run `thuis` and `verleng --dry-run`, then check them against the site. Files: `bin/bibliotheekmb` (`get_loans`, `cmd_verleng`).
- Optional: add a login retry in `session()` (`bin/bibliotheekmb`).
