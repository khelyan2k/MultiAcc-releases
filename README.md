<div align="center">

<img src="docs/logo.png" width="96" alt="MultiAcc logo" />

# MultiAcc

**Epic Games and Roblox account manager for Windows.**
Switch accounts in one click, run several Roblox accounts at once. Lightweight, local and transparent.

**English** · [Français](README.fr.md)

[![Latest release](https://img.shields.io/github/v/release/khelyan2k/MultiAcc-releases?label=release&color=2f7bff)](https://github.com/khelyan2k/MultiAcc-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/khelyan2k/MultiAcc-releases/total?color=2f7bff)](https://github.com/khelyan2k/MultiAcc-releases/releases)
![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0b0c0e)

[**Download MultiAcc**](https://github.com/khelyan2k/MultiAcc-releases/releases/latest)

<img src="docs/screenshots/en-dashboard.png" alt="MultiAcc dashboard" width="900" />

</div>

---

## Features

### Epic Games
- **One-click account switching**: sign in once (with 2FA), then switch accounts without typing your credentials again.
- **Installed games detection**: Fortnite, Rocket League and every game installed through the Epic Games Launcher.
- **Play as any account**: pick the account, click *Play*, and MultiAcc switches and launches the game for you.

### Roblox
- **Multiple accounts**: add accounts through the official Roblox sign-in page.
- **Launch Roblox or a specific game** with the selected account, from a game link or ID.
- **Multi-instance (optional)**: run several Roblox clients at the same time, each with its own account.
- **Open instances**: see which account runs in which client, and close any of them.

### General
- Dashboard with the active account of each platform and your recently played games.
- French and English interface, language chosen during installation.
- Built-in release notes (*What's new*).
- **Automatic updates**: new versions are detected at startup and installed in one click, or automatically if you prefer.
- **Windows startup (optional)**: launch with Windows, in the background in the notification area if you like.
- Small and fast: ~4.5 MB app, ~1.8 MB installer, no background activity.

## Screenshots

| Epic Games | Roblox |
|---|---|
| <img src="docs/screenshots/en-epic.png" alt="Epic Games page" /> | <img src="docs/screenshots/en-roblox.png" alt="Roblox page" /> |
| **What's new** | **Settings** |
| <img src="docs/screenshots/en-changelog.png" alt="What's new page" /> | <img src="docs/screenshots/en-settings.png" alt="Settings page" /> |

*Screenshots taken with demo accounts.*

## Installation

1. Download `MultiAcc_x.y.z_x64-setup.exe` from the [latest release](https://github.com/khelyan2k/MultiAcc-releases/releases/latest).
2. Run it and choose your language (English or Français).
3. MultiAcc installs for your Windows user only. No administrator rights are needed.

> **Windows SmartScreen**: the installer is not code-signed yet, so Windows may show *"Windows protected your PC"*. Click **More info → Run anyway**.

**Requirements**: Windows 10 or 11 (64-bit). Microsoft Edge WebView2 is installed automatically if it is missing.

## How it works

Transparency matters for an app that handles game accounts. Here is exactly what MultiAcc does.

### Epic Games
- When you tick *Remember me* in the Epic Games Launcher, the launcher keeps an encrypted session in its own configuration file.
- MultiAcc **copies that session** when you save an account, and **puts it back** when you switch: it closes the launcher, swaps the session, then restarts the launcher.
- Authentication is done by the launcher itself. MultiAcc **never sees your password** and **sends nothing over the network** for Epic Games.
- Games are launched through the official `com.epicgames.launcher://` link, exactly as from the launcher. Anti-cheat systems are not touched.

### Roblox
- *Add account* opens the **official roblox.com sign-in page** in an isolated window. You sign in yourself (captcha, 2FA). MultiAcc never sees your password.
- MultiAcc keeps the resulting session cookie, encrypted, and uses it to request a one-time **launch ticket**, the same mechanism as the *Play* button on the Roblox website.
- **Multi-instance**: Roblox uses a Windows lock to allow a single window. MultiAcc simply **holds that lock before the first client starts**. Nothing is injected into Roblox and no Roblox file is modified.

## Updates

At startup, MultiAcc reads the `latest.json` file of the [latest release](https://github.com/khelyan2k/MultiAcc-releases/releases/latest). When a new version is available, a banner offers to install it.
Every update is **signed**: MultiAcc checks the signature with the public key built into the app before installing anything. A modified package is rejected.
The startup check can be turned off in *Settings → Updates*, and *Install automatically* installs updates without asking.

## Privacy and security

- **Local only**: everything is stored in `%APPDATA%\app.multiacc.desktop` on your computer.
- **Encrypted sessions**: sessions are encrypted with **Windows DPAPI** and tied to your Windows account.
- **No passwords**: no password is ever stored, in plain text or encrypted.
- **No telemetry**: no analytics, no tracking, no third-party server.
- **Network requests**: MultiAcc only contacts these addresses, over HTTPS:
  - `github.com/khelyan2k/MultiAcc-releases` (update check at startup, can be turned off in *Settings*)
  - `www.roblox.com/login` (the sign-in window)
  - `users.roblox.com/v1/users/authenticated` (account name)
  - `auth.roblox.com/v1/authentication-ticket` and `auth.roblox.com/v1/session/refresh` (launch ticket, session renewal)
  - `games.roblox.com/v1/games/multiget-place-details` (game name)
- **Clean logs**: logs (kept 7 days) never contain cookies, tickets or tokens.
- **Full deletion**: *Settings → Erase all data* removes every account, session and history entry. Removing an account from MultiAcc never deletes the account itself.

Found a security issue? See [SECURITY.md](SECURITY.md).

## FAQ

**Can I get banned for using MultiAcc?**
MultiAcc uses the official launchers and sign-in mechanisms and never modifies games or anti-cheat systems. However, **Roblox does not officially support multi-instance**. It is optional and off by default, and using several clients to automate gameplay (farming) is against the Roblox Terms of Use. Use it at your own risk.

**Why does the Epic Games Launcher restart when I switch?**
The launcher only supports one signed-in session at a time, so it must restart to load the selected account.

**An account asks me to sign in again.**
The session was invalidated by the platform (password change, sign-out from another device, long inactivity). Sign in again; MultiAcc updates the saved session automatically.

**Is the source code available?**
Not at the moment. This repository hosts the official releases, documentation and release notes.

## Known limitations

- Epic Games: one signed-in account at a time (platform limitation). Close your game before switching.
- Roblox multi-instance may stop working after a Roblox update.

## Release notes

See [CHANGELOG.md](CHANGELOG.md) or the *What's new* page inside the app.

## Credits

Developed by **[Khelyan2k](https://github.com/khelyan2k)**.
Built with [Tauri](https://tauri.app), Rust and Svelte. Brand icons from [Simple Icons](https://simpleicons.org) (CC0).

Epic Games, Roblox and GitHub are trademarks of their respective owners. MultiAcc is an independent project and is not affiliated with, endorsed or sponsored by these companies.

## License

MultiAcc is free to download and use. See [LICENSE](LICENSE).
