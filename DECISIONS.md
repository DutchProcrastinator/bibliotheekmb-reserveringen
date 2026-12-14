# DECISIONS.md — Architecture Decision Log

[2026-12-14] Single-file CLI using Playwright login + the site's own REST API — the site has no public API and sits behind Keycloak/kb.nl login, so a real browser session is the only reliable way in.
[2026-12-14] Availability "here" = catGroup 0 only — catGroup 1 is other branches; mixing them made `zoek` claim books were on the shelf locally.
[2026-12-14] `pauzeer` verifies `isPaused` after the update — the library ignores pause dates, so a silent success would mislead.
[2026-12-14] `controle` alerts once per key (state.json) and runs twice a day — avoids repeated Telegram messages for the same loan, fine or wishlist title.
[2026-12-14] Auto-renew (`verleng`) is not on a timer — renewing is the user's call; `controle` only warns about loans that cannot be renewed.
[2026-12-14] Loan history read from `loanhistory?sortBy=TITLE` — other sortBy values return HTTP 400; sorted by date client-side.
