# code-parser

![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white) ![discord.py](https://img.shields.io/badge/discord.py-slash%20commands-5865F2?logo=discord&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-aiosqlite-003B57?logo=sqlite&logoColor=white) ![systemd](https://img.shields.io/badge/deploy-systemd-555555?logo=linux&logoColor=white) [![License: MIT](https://img.shields.io/github/license/ychsieh95/code-parser)](LICENSE)

code-parser is a Discord bot and a CLI tool. It finds video and comic codes in messages, fetches each code's title and cover image, and posts the results.

## Project structure

```text
code-parser/
├── bot/                    # Discord bot
│   ├── main.py             # Entry point
│   ├── db.py               # SQLite storage (channel settings, read receipts)
│   ├── constants.py        # Shared mode constants
│   ├── logger.py           # Shared logger
│   ├── views.py            # ReadActionView (the "Mark as read" button)
│   ├── config/             # channel_settings.db (created at runtime)
│   └── commands/
│       ├── admin.py        # Parsing modes, deletion, read action, retries, server status
│       ├── events.py       # Message handler and lookup commands
│       └── general.py      # /help, /status, /updatelog
├── cli/
│   └── cli.py              # Batch CLI
├── utils/
│   ├── code_parser.py      # Video code scraper (missav.ws)
│   ├── comic_parser.py     # Comic scraper (nhentai, wnacg, JM)
│   ├── discord_webhooker.py
│   ├── telegram_bot.py
│   └── logger.py
├── config/
│   ├── settings.py         # Tokens and folders (ignored by Git)
│   └── settings.example.py
├── assets/
│   ├── images/             # Bot icon and banner
│   └── covers/             # Downloaded cover images
├── deploy/
│   └── discord-bot-code-parser.service  # systemd user unit
├── scripts/
│   └── copy_to_ubuntu.sh   # Copies the project to a remote host with rsync over SSH
└── quick-build.sh          # Installs the bot as a systemd user service
```

## Setup

1. Create a virtual environment and install the dependencies:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

2. Copy the settings template:

   ```bash
   cp config/settings.example.py config/settings.py
   ```

3. Enter these values in `config/settings.py`:

   | Key | Description |
   | --- | --- |
   | `COVER_SAVE_DIR` | The folders for cover images: `code`, and `comic` with `nhentai`, `wnacg`, and `jm` subkeys. The defaults are under `assets/covers/`. |
   | `BOT_TOKEN` | The Discord bot token. |
   | `DISCORD_WEBHOOK_URL` | The Discord webhook URL for CLI notifications. |
   | `TELEGRAM_BOT_TOKEN` | The Telegram bot token for CLI notifications. |
   | `TELEGRAM_CHANNEL_ID` | The Telegram channel ID for CLI notifications. |

4. In the [Discord Developer Portal](https://discord.com/developers/applications), turn on the privileged **Message Content Intent** and **Server Members Intent** for your application. The bot reads message text to find codes. It needs the member list to know who can see a channel for `/set_read_action`.

## Discord bot

### Running

```bash
python3 -m bot.main
```

During development, set `DEV_GUILD_ID` to sync slash commands to one server right away:

```bash
DEV_GUILD_ID=123456789 python3 -m bot.main
```

### Slash commands

**Admin** commands need the Administrator permission:

| Command | Description |
| --- | --- |
| `/enable_parse_code` | Turns on video code parsing in the current channel. |
| `/disable_parse_code` | Turns off video code parsing in the current channel. |
| `/enable_parse_comic` | Turns on comic parsing in the current channel. |
| `/disable_parse_comic` | Turns off comic parsing in the current channel. |
| `/enable_message_deletion` | Deletes the original message after parsing in the current channel. |
| `/disable_message_deletion` | Keeps the original message in the current channel. |
| `/set_read_action <mode>` | Sets what happens to a result after every non-bot member who can see the channel marks it as read: `None` (default), `Mark for delete`, or `Delete`. |
| `/clear_invalid_message` | Removes saved read receipts for messages that no longer exist. |
| `/guild_status` | Shows the parsing status of every channel in the server. |
| `/set_retry_num <count>` | Sets the number of fetch attempts per code (1–10). |
| `/set_latency <seconds>` | Sets the delay between fetch attempts (0.0–60.0 seconds). |

**General** commands:

| Command | Description |
| --- | --- |
| `/parse <codes…>` | Parses codes with the modes that are on in this channel. |
| `/find_code <codes…>` | Fetches video codes in any channel mode. |
| `/find_comic <codes…>` | Fetches comic codes in any channel mode. |
| `/search <keywords> [num]` | Searches for video codes by keyword and fetches each result. Default: 10 results. |
| `/get_latest [num]` | Fetches the latest video codes. Default: 10. |
| `/get_suggestion <code> [num]` | Fetches codes related to a code. Default: 10. |
| `/status` | Shows the parsing modes that are on in this channel. |
| `/help` | Lists the commands. |
| `/updatelog` | Shows the recent update history. |

### How it works

When a parsing mode is on in a channel, the bot does these steps for each message from a person (it ignores bots and webhooks):

1. Finds the codes in the message.
2. Looks up the title and cover image of each code.
3. Posts a reply with a link and the cover image.
4. Deletes the original message, if message deletion is on for the channel.

If `/set_read_action` is not `None`, each result also gets a "☑️ Mark as read" button. When every non-bot member who can see the channel has clicked it, the bot applies the action:

- **Mark for delete**: changes the message to `[REMOVED] <original content>` and removes the cover image.
- **Delete**: deletes the message.

SQLite stores who has clicked each button. The bot registers the button as a persistent view on startup, so the button and its progress still work after a restart.

### Supported code formats

| Type | Examples |
| --- | --- |
| Video | `ABC-123`, `ABCD-1234`, `FC2-PPV-123456` |
| Comic (nhentai) | `123456`, `n123456` |
| Comic (wnacg) | `w123456`, `wn123456` |
| Comic (JM) | `jm123456`, `j123456` |

JM (18comic.vip) cuts its page images into shuffled horizontal strips to block scraping. The bot puts the first page back together with the site's own descrambling scheme, then saves it as the cover.

### Deploy with systemd

`quick-build.sh` installs the bot as a systemd user service. It copies the project to `~/.local/bin/code-parser`, creates a virtual environment there, installs the dependencies, and starts `discord-bot-code-parser.service`. It stops if `config/settings.py` is missing.

```bash
./quick-build.sh
```

To install the unit by hand instead:

```bash
cp deploy/discord-bot-code-parser.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now discord-bot-code-parser
```

The unit expects the project and its `.venv` in `~/.local/bin/code-parser`.

## CLI

The CLI processes codes in batches. It can send the results to a Discord webhook or Telegram.

```bash
python3 -m cli.cli --codes ABC-123 DEF-456
python3 -m cli.cli --input-file codes.txt --output-file results.txt
python3 -m cli.cli --input-file codes.txt --notify all
python3 -m cli.cli --search "keywords" --filter uncensored
python3 -m cli.cli --get-latest 20
python3 -m cli.cli --get-suggestion ABC-123
```

| Argument | Description |
| --- | --- |
| `--codes` | One or more codes. |
| `--input-file` | A text file with one code per line. |
| `--output-file` | Saves the results to a file. The CLI backs up an existing file first. |
| `--notify` | Sends the results to `discord`, `telegram`, or `all`. |
| `--search` | Searches for video codes by keyword. |
| `--filter` | Filters `--search` results: `jav`, `uncensored`, `uncensored-leak`, `individual`, or `chinese-subtitle`. |
| `--get-latest [NUM]` | Fetches the latest NUM codes. Default: 10. |
| `--get-suggestion` | Fetches codes related to a code. |

## Requirements

| Package | Used for |
| --- | --- |
| `aiosqlite` | Async SQLite for channel settings and read receipts. |
| `beautifulsoup4` | HTML parsing for titles and covers. |
| `curl_cffi` | An HTTP client that impersonates a browser. |
| `discord.py` | The Discord bot framework. |
| `discord-webhook` | The Discord webhook client for the CLI. |
| `httpx` | Async HTTP for the Telegram API. |
| `pillow` | Image decoding for JM page descrambling. |
| `python-telegram-bot` | The Telegram bot client. |
| `requests` | HTTP exceptions for the webhook client. |

## Documentation

| Document | Covers |
| --- | --- |
| [CONTRIBUTING.md](docs/CONTRIBUTING.md) | Manual checks and command rules. |
| [PRIVACY.md](docs/PRIVACY.md) | What the bot reads, stores, and sends. |
| [SECURITY.md](docs/SECURITY.md) | Vulnerability reporting and the trust boundary. |
| [Update history](docs/update-history/) | Bot and CLI changes and project changes. |

## License

[MIT](LICENSE)
