# Project update history

Changes to deployment, tooling, and documentation.

## Unreleased

### Bot structure

Splits the bot into `bot/main.py`, `bot/db.py`, and command groups under `bot/commands/`, and moves shared scrapers and senders to `utils/`.

### Coding-agent instructions

Adds `CLAUDE.md` with the commit message rule: no `Co-Authored-By:` trailer or other AI attribution line.

### Contributor, privacy, and security documentation

Adds `docs/CONTRIBUTING.md`, `docs/PRIVACY.md`, `docs/SECURITY.md`, and this update history. They cover manual checks and command rules for contributors; the messages the bot reads, the data it stores, and the sites it contacts; and the token, intent, and deployment trust boundary.

### Deployment scripts

Adds `quick-build.sh`, which installs the bot as a systemd user service, the `deploy/discord-bot-code-parser.service` unit, and `scripts/copy_to_ubuntu.sh`.

### README

Rewrites the README with badges, the full CLI options, the required intents, `quick-build.sh`, and the corrected message deletion behavior.
