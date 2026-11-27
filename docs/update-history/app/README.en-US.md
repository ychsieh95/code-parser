# App update history

Changes that bot and CLI users can notice.

## Unreleased

### Code and comic parsing

Finds video codes and nhentai, wnacg, and JM comic codes in each line of a message, fetches the title and cover, and posts a reply with a link. A summary follows when a message has several lines.

### Direct lookups and search

Adds `/parse`, `/find_code`, `/find_comic`, `/search`, `/get_latest`, and `/get_suggestion`, and the matching `--search`, `--filter`, `--get-latest`, and `--get-suggestion` CLI options.

### Help and update log

Adds `/help`, which lists the commands, `/status`, and `/updatelog`, which shows recent bot changes.

### JM cover descrambling

Puts JM's scrambled first page back together before saving it as the cover.

### wnacg comics

Looks up `w123456` and `wn123456` codes on wnacg, which the bot used to report as not supported yet.

### Message deletion

Adds `/enable_message_deletion` and `/disable_message_deletion`, which choose whether the bot deletes the original message after parsing.

### Notifications from the CLI

Sends CLI results to a Discord webhook or a Telegram channel with `--notify`.

### Parsing modes

Adds admin commands to turn code and comic parsing on and off per channel, show the status of every channel, and set the retry count and delay.

### Read actions

Adds a "Mark as read" button and `/set_read_action`. When everyone who can see the channel has clicked it, the bot marks the result as removed or deletes it. Read receipts survive restarts, and `/clear_invalid_message` removes receipts for deleted messages.
