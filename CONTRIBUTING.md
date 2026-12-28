# Contributing to SPORE OS

`main` is the core release branch for **SPORE OS Alpha 0.0.3**. Urgent hotfixes (`0.0.3.x`) are deployed through `SPORE-linux/spore-updates` before being merged into the next major milestone.

## Development Workflow

1. **Task Assignment:** Specific modules or features are assigned to trusted contributors.
2. **Review & Integration:** Completed modules are reviewed directly by the project lead before being merged into the main codebase and OTA update channel.
3. **AI-Assisted Code Policy:** Contributions created with AI assistance are welcome **only if you fully understand the code and can clearly explain how every part of it works**. Blindly copy-pasted code without explanation will be rejected.

## System Architecture & Commands

| Command | Purpose |
| :--- | :--- |
| `sudo ./deploy.sh` | Deploys source files into `/opt/spore` |
| `python3 /opt/spore/restart_ui.py` | Reloads the live desktop panel, notifications, and widgets |
| `python3 /opt/spore/icons/sync_icons.py` | Renders custom SVG icons into PNG sizes and updates the GTK cache |
| `python3 /opt/spore/update/spore-update.py --check` | Checks `/etc/spore/update.json` against the remote OTA manifest |
| `python3 /opt/spore/update/spore-update-gui.py` | Opens the graphical OTA updater |

## Bug Reports & Ideas

You do not need to write code to help improve SPORE OS. Feel free to submit bug reports, UI suggestions, and feature ideas via **GitHub Issues**, our **Telegram channel**, or **Discord**.
