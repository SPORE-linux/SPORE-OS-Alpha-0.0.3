# Contributing to SPORE OS

`main` is the core release branch for **SPORE OS**. Incremental patches and fast hotfixes across releases are delivered via `SPORE-linux/spore-updates` before being consolidated into major milestones.

## Development Workflow

1. **Task Assignment & Review:** Specific modules or features can be assigned to contributors and are reviewed directly by the project lead before being merged into the main codebase.
2. **Code Quality & Style:** Contributions (including AI-assisted code) are accepted if the implementation **works reliably**, matches the **visual and architectural style** of SPORE OS, and the author understands at least the core logic of how it works.
3. **Clean & Self-Contained:** High-quality, well-structured solutions are always welcome.

## System Commands

| Command | Purpose |
| :--- | :--- |
| `sudo ./deploy.sh` | Deploys source files into `/opt/spore` |
| `python3 /opt/spore/restart_ui.py` | Reloads the live desktop panel, notifications, and widgets |
| `python3 /opt/spore/icons/sync_icons.py` | Renders custom SVG icons into PNG sizes and updates the GTK cache |
| `python3 /opt/spore/update/spore-update.py --check` | Checks `/etc/spore/update.json` against the remote OTA manifest |
| `python3 /opt/spore/update/spore-update-gui.py` | Opens the graphical OTA updater |

## Bug Reports & Ideas

You do not need to write code to help improve SPORE OS. Feel free to submit bug reports, UI suggestions, and feature ideas via **GitHub Issues**, our **Telegram channel**, or **Discord**.
