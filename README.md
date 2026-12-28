<div align="center">

<img src=".github/assets/logo.png" width="110" height="110" alt="SPORE OS Logo">

# SPORE OS

### Lightweight Void Linux distribution with a custom Python, GTK3 & Cairo desktop ecosystem

![Release](https://shields.io)
![Base](https://shields.io)
![Wayland](https://shields.io)
![License](https://shields.io)

[**Download ISO**](#-installation--download) • [**Screenshots**](#-screenshots) • [**Contributing**](CONTRIBUTING.md) • [**Security**](SECURITY.md) • [**Community**](#community--bug-reports)

</div>

---

## Overview

**SPORE OS** is an independent desktop operating system built on top of **Void Linux (`x86_64`)** and **runit**. Instead of relying on standard desktop environments, the entire visual shell is written from scratch in **Python 3**, **GTK3**, and **Cairo** over **labwc** (Wayland).

- **Minimal Footprint:** ~550 MB RAM at idle.
- **Custom Desktop Shell:** Custom dock/panel, live notification daemon, native settings center, `spor-terminal`, lockscreen, widgets, and OOBE first-run setup wizard.
- **Adaptive Visual Engine:** Automatically extracts dominant colors from your active wallpaper and updates UI accents in real time.
- **Original Icon & Cursor Pack:** Handcrafted SVG icon set and custom cursor theme designed specifically for SPORE OS.
- **OTA Rolling Patches:** Base releases stay frozen here, while hotfixes (`0.0.3.x`) are delivered seamlessly through [`SPORE-linux/spore-updates`](https://github.com).

---

## Screenshots

<div align="center">
  <table>
    <tr>
      <td><img src=".github/assets/desktop-main.png" alt="SPORE OS Desktop" width="420"></td>
      <td><img src=".github/assets/theme-green.png" alt="Adaptive Green Theme" width="420"></td>
    </tr>
    <tr>
      <td align="center"><sub>Desktop & Top Panel</sub></td>
      <td align="center"><sub>Adaptive Engine — Forest Green</sub></td>
    </tr>
    <tr>
      <td><img src=".github/assets/theme-blue.png" alt="Adaptive Blue Theme" width="420"></td>
      <td><img src=".github/assets/theme-purple.png" alt="Adaptive Purple Theme" width="420"></td>
    </tr>
    <tr>
      <td align="center"><sub>Adaptive Engine — Alpine Blue</sub></td>
      <td align="center"><sub>Adaptive Engine — Twilight</sub></td>
    </tr>
  </table>
</div>

---

## Installation & Download

Because ISO images exceed standard Git repository file limits, official `.iso` builds are hosted externally and linked below:

- **Latest Build:** `SPORE-OS-Alpha-0.0.3-x86_64.iso`
- **Download Mirror:** *Link will be added here upon ISO upload (Google Drive / Cloud)*
- **Minimum Requirements:** 64-bit x86 CPU, 2 GB RAM (4 GB recommended), 15 GB storage.

---

## Community & Bug Reports

Found a bug, visual glitch, or have an idea for SPORE OS? Reach out directly:

- **GitHub Issues:** Open a ticket in the **Issues** tab of this repository.
- **Telegram Organization Channel:** `@SPORE_linux` *(update with your exact link)*
- **Developer Discord / Telegram:** `rusl0n` *(update with your exact handle/invite)*

---

## License & Usage Terms

This project is **Source-Available for Personal Use Only**. You are welcome to inspect the code and run SPORE OS on your own hardware, but **creating derivative Linux distributions, commercial use, or rebranding is strictly prohibited**. See the [LICENSE](LICENSE) file for full details.
