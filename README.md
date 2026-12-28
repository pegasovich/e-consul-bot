# e-Consul appointment bot

The bot signs in to [e-consul.gov.ua](https://e-consul.gov.ua), the online portal of Ukrainian consulates, fills in an application, watches for free appointment slots and books the first one it finds. You control it through Telegram. It drives the site with Playwright and regular Google Chrome.

The repository contains two independent programs:

| Program | For | Status |
|---|---|---|
| `SlotVisitHelp.py` | One user, one browser | Main |
| `booking_bot.py` | Several users, a queue and workers | Experimental, see [known limitations](ARCHITECTURE.md#known-limitations) |

How it works inside: [ARCHITECTURE.md](ARCHITECTURE.md).

The bot's Telegram messages and the code comments are in Russian and Ukrainian.

## Getting started

You need Python 3.10+ (tested on 3.13) and Google Chrome.

```powershell
pip install playwright python-telegram-bot python-dotenv
```

Create a `.env` file next to the programs:

```ini
PROD_BOT_TOKEN=bot token for SlotVisitHelp.py
MY_TELEGRAM_ID=your Telegram ID
DEV_BOT_TOKEN=bot token for booking_bot.py
OWNER_TELEGRAM_ID=Telegram ID of the booking_bot.py administrator
```

Start the main bot:

```powershell
python SlotVisitHelp.py
```

The bot asks for the sign-in method and the application details in Telegram. For Diia or BankID it sends a QR code that you confirm in the app.

> When the bot finds a free slot, it books it immediately without asking again.

## `SlotVisitHelp.py` options

| Option | What it does |
|---|---|
| `--new` | Ask for the application details again instead of reusing the previous ones |
| `--headless` | Run the browser without a window |
| `--manual-mode` | Show the browser window and keep it open at the end, for debugging |
| `--verbose-telegram` | Report every step in Telegram |
| `--show-rotation-log` | Show how long sessions lasted and how tokens changed |
| `--check-tokens` | Show the state of the saved token |
| `--process-id NAME` | Process name used in logs and folders |

The other options (`--resilient-mode`, `--proactive-refresh`, `--safe-hours-only`, `--test-*`, `--wait-until-expired`) are experimental. Their problems are described in [known limitations](ARCHITECTURE.md#known-limitations).

## Data stored on disk

The program folder holds session tokens and application details. If you sign in with a key file, it also holds that file and its password in plain text. These folders are listed in `.gitignore`. Do not publish them or put them in shared cloud folders: anyone with the key and the password can sign documents on the owner's behalf.
