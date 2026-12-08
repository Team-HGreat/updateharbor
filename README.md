# HGreat's UpdateHarbor

All updates for your Windows PC in one place – and optionally for your Linux server too.
User interface in English, German, Spanish, French and Italian.

- **Programs** – newer versions via winget, update one or all with a click
- **Windows Update** – including drivers and firmware/BIOS, shown separately, pick what you want
- **Problem devices** – devices with errors in the Device Manager, BIOS/model/graphics driver with links to the vendor
- **Hardware** – processor, memory modules, graphics, drives with health status, partitions, network – copy it as text in one click
- **Software** – all installed programs, search and sort, uninstall with the vendor's own uninstaller
- **Harbor apps** – TuneHarbor, RiffHarbor, ShellHarbor and UpdateHarbor itself
- **Server (optional)** – over SSH: system packages (apt, security updates marked, `omv-upgrade` on OpenMediaVault), Docker containers (compares with the registry), firmware via fwupd, reboot needed
- **Hide entries** you don't want to update – they are not counted and skipped by "Update all"
- Nothing is ever installed automatically – only when you press a button. Checks on start and every 6 hours, with a notification when something new turns up.

Part of the Harbor family: [TuneHarbor](https://github.com/Team-HGreat/tuneharbor) · [RiffHarbor](https://github.com/Team-HGreat/riffharbor) · [ShellHarbor](https://github.com/Team-HGreat/shellharbor)

## Download

Windows: [Releases](https://github.com/Team-HGreat/updateharbor/releases) – `UpdateHarbor-Setup-x.y.z.exe` (updates itself automatically) or `UpdateHarbor-Portable-x.y.z.exe`.

The setup is not signed yet, so Windows SmartScreen may warn the first time ("More info" › "Run anyway").

## Server check

*Settings › Server*: add your server, create the key and transfer it once with your password (the password is never stored). Actions that need root ask for the `sudo` password each time – it is passed for that one command only.

## Disclaimer

Provided "as is", without warranty. Driver, firmware and BIOS updates and server updates can damage your system – make a backup first. Contains AI-generated elements. For private, non-commercial use only.

Like it? [Donate via PayPal](https://paypal.me/TeamHGreat) ♥

© 2026 Team HGreat
