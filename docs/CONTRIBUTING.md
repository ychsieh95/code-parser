# Contributing

Issues and pull requests are welcome.

## Requirements

- Python 3.10 or later
- The packages in `requirements.txt`
- A Discord application and a test server for bot changes, with the Message Content and Server Members intents turned on

## Before submitting a change

The project has no automated tests. Check changes by hand:

```bash
python3 -m compileall -q bot cli utils config
DEV_GUILD_ID=<your test server ID> python3 -m bot.main
python3 -m cli.cli --codes ABC-123
```

With `DEV_GUILD_ID` set, slash commands sync to your test server right away. Try each command you changed, and post sample messages in a channel with the matching parsing mode on.

## Guidelines

- **Commands live in `bot/commands/`:** admin commands in `admin.py`, message handling and lookups in `events.py`, and help and status in `general.py`. Admin commands need the Administrator permission.
- **Update `/help` and `/updatelog`** when you add or change a command, and keep the README command tables in step.
- **Scrapers** live in `utils/code_parser.py` and `utils/comic_parser.py`. Respect the retry count and delay settings, and do not add new sites without a clear need.
- **Database changes** go in `bot/db.py`, with `CREATE TABLE IF NOT EXISTS` so existing databases keep working.
- **Record every change** in the right bilingual history pair under [update-history/](update-history/): `app/` for changes that bot or CLI users can notice, and `project/` for deployment, tooling, and documentation. Add entries under the `Unreleased` (`未發行`) group, sorted alphabetically by English title, with matching Traditional Chinese entries in the same order.

## Secrets

Never commit `config/settings.py`, bot tokens, webhook URLs, or the `bot/config/channel_settings.db` database.
