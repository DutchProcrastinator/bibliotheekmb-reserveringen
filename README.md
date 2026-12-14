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
```bash
.venv/bin/python bin/bibliotheekmb                          # print status
.venv/bin/python bin/bibliotheekmb --json ~/bib.json        # also write JSON (atomic)
.venv/bin/python bin/bibliotheekmb --json ~/bib.json --quiet
```
Env: `BIB_BRANCH` (default `5016`, Loon op Zand), `BIB_CREDENTIALS` (credentials path).

JSON: `{updated, total, ready, items:[{title, author, status, status_code, ready, queue_position, pickup, placed, number, paused}]}`; ready items sort first.

## homelab-bot
Run it from a timer on the LXC with `--json /var/lib/bibliotheekmb/reserveringen.json --quiet`, then add a `services/bibliotheek.sh` that cats that file. Not set up yet.

License: GPL-3.0-or-later.
