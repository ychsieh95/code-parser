# Security Policy

## Supported version

Security fixes are provided for the latest version on `main`.

## Reporting a vulnerability

Use the repository's private GitHub Security Advisory reporting flow. Do not post bot tokens, webhook URLs, or `config/settings.py` contents in a public issue.

## Trust boundary

**Tokens.** `config/settings.py` holds the Discord bot token, the webhook URL, and the Telegram bot token in plain text. Git ignores it. Anyone with the bot token controls the bot, so keep the file readable only by your user and reset the token if it leaks.

**Permissions.** Admin commands need the Administrator permission in the server. The bot needs permission to read, send, and manage messages only in the channels where you use it.

**Privileged intents.** The bot uses the Message Content and Server Members intents, so it can read messages and member lists in every channel it can see. Give it access only to the channels it needs.

**Input.** The bot accepts only lines that match the supported code formats. It sends codes and search keywords to the scraped sites URL-encoded.

**Scraped content.** Titles and images come from third-party sites. The bot posts them as plain text and image attachments. The sites can change or serve unexpected content, so use the bot only in age-restricted channels where that content is allowed.

**Deployment.** The systemd unit runs as your user, with the project and virtual environment under `~/.local/bin/code-parser`.
