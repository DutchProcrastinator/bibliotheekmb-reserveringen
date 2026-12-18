# TASKS.md — Project State & Continuity Tracker

## Current Focus
Commands for reservations, loans, wishlist and alerts are complete and deployed. Waiting for real-world use.

## Immediate Next Steps
1. First real loan: check `thuis` and `verleng --dry-run` against live data (only tested with mocks so far).
2. Retry login once inside `session()` to avoid the occasional "Timed out waiting for login" on back-to-back runs.
3. Optional: reserve straight from Telegram via homelab-bot (`reserveer`/`annuleer` need a login, so a bot command should call the CLI).
4. Optional: `verleng` on a timer if you want automatic renewals.

## Active Bugs / Blockers
- Pausing a reservation has no effect at this library (site feature switched off); `pauzeer` reports that.

## Recently Completed
- [2026-12-14] Added reserveer, annuleer, ophaalplek, pauzeer, boetes, historie, verlanglijst, controle; fixed local-availability in zoek; deployed `bibliotheekmb-controle.timer`.
- [2026-12-18] `find_hold` (annuleer/pauzeer/ophaalplek): matches the listed `title (author)`, NFC-normalized (API returns decomposed accents), curly quotes = straight.
