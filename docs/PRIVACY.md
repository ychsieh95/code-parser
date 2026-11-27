# Privacy

code-parser is a self-hosted Discord bot and CLI. It has no analytics or telemetry. This page describes what the code reads, stores, and sends.

## What the bot reads

- **Messages** from people in channels where a parsing mode is on. The bot reads the text to find codes. It ignores bots and webhooks, and it does not read channels where every mode is off.
- **Member lists**, to know who can see a channel when it applies a read action.

## What the bot stores

The SQLite database `bot/config/channel_settings.db` holds:

- Channel IDs with their parsing modes, message deletion setting, and read action.
- Read receipts: the message ID, channel ID, and user ID of each person who clicked "Mark as read".

It does not store message text. `/clear_invalid_message` removes read receipts for deleted messages. Cover images are saved to the folders in `COVER_SAVE_DIR`.

## What the bot and CLI send

| Host | What |
| --- | --- |
| Discord | The bot's replies, cover images, and message deletions. |
| `missav.ws`, `fourhoi.com`, and `client-rapi-missav.recombee.com` | Video codes and search keywords, to fetch titles, covers, search results, the latest codes, and suggestions. |
| `nhentai.net` and `18comic.vip` | Comic codes, to fetch titles and covers. |
| Discord webhook and `api.telegram.org` | CLI results, only with `--notify`. |

These sites see the server's IP address and the codes or keywords that people posted.

## Message deletion

If message deletion is on in a channel, the bot deletes each original message after it posts the result. Tell channel members before you turn it on.
