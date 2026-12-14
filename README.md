# bibliotheekmb-reserveringen

CLI that shows the status of your reservations on [bibliotheekmb.nl](https://www.bibliotheekmb.nl) (Bibliotheek Midden-Brabant, Wise OPAC): queue position, status and whether a book is ready for pickup. Optionally writes a JSON file that [homelab-bot](https://github.com/DutchProcrastinator/homelab-bot) can read.

## How it works
The site has no public API and sits behind a login (Keycloak + kb.nl). The script logs in with a headless Chromium (Playwright) and reads the hold list the site loads itself.

## Setup
```bash
python3 -m venv .venv && .venv/bin/pip install playwright && .venv/bin/playwright install chromium
mkdir -p ~/.config/bibliotheekmb
printf 'BIB_USER=your_username\nBIB_PASS=your_password\n' > ~/.config/bibliotheekmb/credentials
chmod 600 ~/.config/bibliotheekmb/credentials
```

## Usage
Run with `.venv/bin/python bin/bibliotheekmb <command>`. No command = `reserveringen`.

| Command | What it does |
|---|---|
| `reserveringen [--json PATH] [--notify] [--quiet]` | Status of your reservations (queue position, ready for pickup). `--json` writes a file for homelab-bot; `--notify` messages Telegram on changes (see below). |
| `thuis [--json PATH]` | What you have at home, days left, renewable or not. |
| `verleng [--days N] [--all] [--dry-run]` | Renews renewable loans due within N days (default 3), or all with `--all`. Run it from a timer to renew automatically. |
| `zoek "<onderwerp>" [--scope subject\|anything\|title\|author\|genre] [--woord] [--bereik vestiging\|alle\|nederland] [--limit N] [--type Boek\|alles]` | Search the catalogue, newest acquisitions first. Default: subject heading (falls back to free text), all branches, books only. `--scope genre` filters on the book's genre (e.g. `thriller`); `--scope title`/`author` find a specific book or writer; `--woord` keeps only whole-word matches (`AI`, not Ai Weiwei). Tip: use the full subject, e.g. `"kunstmatige intelligentie"` (`AI` alone matches e.g. Ai Weiwei). |
| `interesse [check]` | New titles since the last check for the topics you follow. |
| `interesse toevoegen "<onderwerp>"` / `lijst` / `verwijder "<onderwerp>"` | Manage topics (stored in `~/.config/bibliotheekmb/interests.json`; titles present when you add a topic count as already seen). `interesse --notify` messages Telegram when there is something new. |
| `reserveer <id>... [--ophalen VESTIGING] [--dry-run]` | Reserve titles by id (the `[id ...]` shown by `zoek` and `verlanglijst`). Pickup branch by name or number, default `BIB_BRANCH`. |
| `annuleer <reservering> [--dry-run]` | Cancel a reservation, given by id, reservation number or part of the title. |
| `ophaalplek <reservering> <vestiging>` | Change the pickup branch of a reservation. |
| `pauzeer <reservering> --tot DATUM` / `--hervat` | Pause or resume a reservation. Bibliotheek Midden-Brabant ignores pausing (the site has it switched off), so this reports that it did not take effect. |
| `boetes` | Outstanding amount, fines, overdue loans and the end date of your membership. |
| `historie [tekst] [--limit N]` | Loan history, newest first, optionally filtered on title or author. |
| `verlanglijst [lijst\|beschikbaar]` / `toevoegen <id>...` / `verwijder <id>...` | Your wishlist, which titles are on the shelf in your branch, and add or remove titles. |
| `controle [--days N] [--pas-dagen N] [--notify] [--quiet]` | Alerts in one pass: unrenewable loans due soon, outstanding fines, membership ending, and wishlist titles that just became available in your branch. `--notify` messages Telegram once per new alert (state in `~/.config/bibliotheekmb/state.json`). |

Env: `BIB_BRANCH` (default `5016`, Loon op Zand), `BIB_CREDENTIALS` (credentials path).

Availability: `hier aanwezig` means on the shelf in `BIB_BRANCH`; `elders aanwezig` means in another branch.

Status: `reserveringen`, `zoek`, `interesse`, `reserveer`, `annuleer`, `ophaalplek`, `boetes`, `historie`, `verlanglijst` and `controle` are tested against the live site. `thuis` and `verleng` follow the site's own code (`GET/PUT /restapi/patron/<id>/library/I055/loan`) and were tested with mocked data only, because nothing was on loan at the time: check the first real run (use `verleng --dry-run` first).

Reservations JSON: `{updated, total, ready, items:[{title, author, status, status_code, ready, queue_position, pickup, placed, number, paused}]}`; ready items sort first.

## Hourly checks with Telegram alerts (homelab-bot LXC)
`bibliotheekmb-controle.timer` runs `controle --notify` at 08:00 and 17:00. `bibliotheekmb-interesse.timer` runs `interesse --notify` hourly; the followed topics live in `/root/.config/bibliotheekmb/interests.json` on the LXC (currently `kunstmatige intelligentie` and `AI --scope anything --woord`).

`--notify` compares the fresh result with the previous `--json` file and sends a Telegram message (token/chat from `/etc/homelab-bot/bot.env`) on: new reservation, ready for pickup, status change, queue position change, reservation gone. First run only sets the baseline. After 3 failed runs in a row it warns once.

`bin/deploy` installs it on the LXC (`/opt/bibliotheekmb`, own venv + Chromium, credentials in `/etc/bibliotheekmb/credentials`, `bibliotheekmb.timer` hourly). The state file `/var/lib/homelab-bot/bibliotheek.json` is read by homelab-bot (`services/bibliotheek.sh`, `/bibliotheek`).

License: GPL-3.0-or-later.
