<div align="center">

<img src="docs/logo.png" width="96" alt="MultiAcc logo" />

# MultiAcc

**One place for all your game accounts on Windows.**
Switch Epic Games, Riot Games, Ubisoft Connect, Rockstar Games and Roblox accounts in one click,
and run several Roblox accounts at the same time.

**English** · [Français](README.fr.md)

[![Latest release](https://img.shields.io/github/v/release/khelyan2k/MultiAcc-releases?label=release&color=2f7bff)](https://github.com/khelyan2k/MultiAcc-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/khelyan2k/MultiAcc-releases/total?color=2f7bff)](https://github.com/khelyan2k/MultiAcc-releases/releases)
![Windows 10 | 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0b0c0e)
![Free](https://img.shields.io/badge/price-free-0b0c0e)

### [⬇ Download MultiAcc](https://github.com/khelyan2k/MultiAcc-releases/releases/latest)

<sub>Windows 10/11 64-bit · ~2 MB installer · no administrator rights needed</sub>

<br />

<img src="docs/demo-en.gif" alt="MultiAcc demo: dashboard, platforms and settings" width="900" />

</div>

---

## Contents

- [Why MultiAcc](#why-multiacc)
- [Supported platforms](#supported-platforms)
- [Features](#features)
- [Screenshots](#screenshots)
- [Installation](#installation)
- [Quick start](#quick-start)
- [How it works](#how-it-works)
- [Privacy and security](#privacy-and-security)
- [FAQ](#faq)
- [Known limitations](#known-limitations)
- [Release notes](#release-notes) · [Credits](#credits) · [License](#license)

## Why MultiAcc

- **One click instead of signing out and in again**: sign in once per account (2FA included), then switch whenever you want.
- **Your credentials stay yours**: MultiAcc never sees or stores a password. Saved sessions are encrypted on your PC with Windows DPAPI.
- **Official mechanisms only**: games are launched by the official launchers. No game file, anti-cheat or protection is modified or bypassed.
- **Light and discreet**: ~5 MB app, no background activity, launchers restarted without stealing focus.

## Supported platforms

| Platform | Account switching | Installed games | Highlights |
|---|:---:|:---:|---|
| **Epic Games** | ✅ | ✅ | Fortnite, Rocket League… New and previous Epic Games Launcher |
| **Riot Games** | ✅ | ✅ | League of Legends, VALORANT, Teamfight Tactics and other Riot games |
| **Ubisoft Connect** | ✅ | ✅ | Every game installed through Ubisoft Connect |
| **Rockstar Games** | ✅ | ✅ | Social Club accounts, GTA V, Red Dead Redemption 2… |
| **Roblox** | ✅ | ✅ | Several accounts **and several clients at once** (optional multi-instance) |

## Features

**Accounts**
- One-click switching on every platform, the active account is always shown.
- **Profile pictures**: click an account's avatar to pick a letter, a number or a design from the catalog, or import an image.
- **Categories** shown as cards (a click opens the category), **favorite accounts** first, custom order or sort by name / recent use, search and paging, and a **right-click menu** on each account.
- Rename or remove an account at any time. Removing an account from MultiAcc **never deletes the real account**, only its local data.
- The Dashboard shows the active account of each platform (four at a time, the others with the arrows) and your recently played games.

**Games**
- Installed games detected automatically for each platform, with their real icons (taken from each game's executable) and search.
- **Play** launches the game with the active account; **Open folder** opens its install folder.
- **Favorite games** (star) are always shown first: one shared list, or a list per account.
- **End task** closes an open game in one click, to quickly launch another one.
- **Right-click a game** to play, end it, open its folder, add it to favorites or manage **its settings per account** (keybinds, camera, FOV…): Rocket League, Fortnite and VALORANT, with a backup and undo.
- **Windows graphics mode** (power saving / high performance) and **game language** from the same right-click menu, plus an **Open / Close** button for each launcher.
- **Game settings window** (right-click a game): save settings profiles, apply them to any account, transfer them from one account to another, and export / import them as a file.
- **Play** stays greyed out ("Signing in…") while the launcher signs in the account, and while a game is open on launchers that run one game at a time. Detection reads the launcher's own state, so it adapts to every PC.

**Roblox**
- Accounts added through the **official roblox.com sign-in page** (captcha and 2FA handled by Roblox).
- Launch Roblox or a specific game from a link or an ID with the selected account.
- The selected account also applies when Roblox is started outside MultiAcc (shortcut, website).
- **Multi-instance (optional)**: several Roblox clients open at the same time, each with its own account, and the list of open instances.

**App**
- French and English interface, chosen in the installer and changeable in *Settings*.
- **Customizable sidebar**: platform order and hidden platforms.
- **Automatic updates**, signed and verified; optional automatic installation.
- **Windows startup (optional)**, in the background in the notification area if you like.
- Built-in release notes (*What's new*).

## Screenshots

| Dashboard | What's new |
|:---:|:---:|
| <img src="docs/screenshots/en-dashboard.png" alt="Dashboard" /> | <img src="docs/screenshots/en-changelog.png" alt="What's new page" /> |
| **Epic Games** | **Riot Games** |
| <img src="docs/screenshots/en-epic.png" alt="Epic Games page" /> | <img src="docs/screenshots/en-riot.png" alt="Riot Games page" /> |
| **Ubisoft Connect** | **Rockstar Games** |
| <img src="docs/screenshots/en-ubisoft.png" alt="Ubisoft Connect page" /> | <img src="docs/screenshots/en-rockstar.png" alt="Rockstar Games page" /> |
| **Roblox** | **Settings** |
| <img src="docs/screenshots/en-roblox.png" alt="Roblox page" /> | <img src="docs/screenshots/en-settings.png" alt="Settings page" /> |

<p align="center"><sub>Screenshots taken with demo accounts.</sub></p>

## Installation

1. Download `MultiAcc_x.y.z_x64-setup.exe` from the [latest release](https://github.com/khelyan2k/MultiAcc-releases/releases/latest).
2. Run it and choose your language (**English** or **Français**).
3. MultiAcc installs for your Windows user only, without administrator rights.

> [!NOTE]
> The installer is not code-signed yet, so Windows SmartScreen may show *"Windows protected your PC"*. Click **More info → Run anyway**.

**Requirements**: Windows 10 or 11 (64-bit). Microsoft Edge WebView2 is installed automatically if it is missing.

**Updating**: MultiAcc checks for a new version at startup and installs it in one click (or automatically, see *Settings → Updates*). Your accounts and settings are kept.

**Uninstalling**: *Windows Settings → Apps → MultiAcc → Uninstall*. To also erase your saved accounts, first use *Settings → Erase all data* in MultiAcc.

## Quick start

**Epic Games, Riot Games, Ubisoft Connect, Rockstar Games**
1. Sign in to the official launcher with *Remember me* / *Stay signed in* checked.
2. Open the platform page in MultiAcc, name the account in the banner at the top and click **Save**.
3. To add another account, click **Add account**: MultiAcc signs the launcher out (the saved account keeps its session), then repeat steps 1 and 2.
4. Click **Use** on an account to switch. The launcher uses it the next time it starts, or when you launch a game from MultiAcc.

**Roblox**
1. Click **Add account** and sign in on the official Roblox page that opens.
2. Click **Select** on an account, then **Open Roblox** or paste a game link.
3. For several accounts at once, enable *Multi-instance* in *Settings*, then use **New instance**.

## How it works

Transparency matters for an app that handles game accounts. Here is exactly what MultiAcc does.

<details>
<summary><b>Epic Games</b></summary>

- **New Epic Games Launcher**: its session is kept in `auth\access-token-prod.dpapi` (encrypted by Windows) and in an entry of the Windows Credential Manager. MultiAcc copies them when you save an account and puts them back when you switch. The tokens stay bound to this PC's device key: nothing is bypassed.
- **Previous launcher**: when you tick *Remember me*, it keeps an encrypted session in its own configuration file (`GameUserSettings.ini`).
- MultiAcc **copies that session** when you save an account, and **puts it back** when you switch: it closes the launcher, swaps the session, then restarts the launcher in the background.
- Authentication is done by the launcher itself. MultiAcc **never sees your password** and **sends nothing over the network** for Epic Games.
- Games are launched through the official `com.epicgames.launcher://` link, exactly as from the launcher.

</details>

<details>
<summary><b>Riot Games, Ubisoft Connect and Rockstar Games</b></summary>

- Same principle as Epic Games: MultiAcc copies the *Stay signed in* session files of the client and puts them back when you switch:
  - Riot Games: `RiotGamesPrivateSettings.yaml`
  - Ubisoft Connect: `user.vdat` and `ConnectSecureStorage.dat`
  - Rockstar Games: the Social Club profile, `autosignin.dat` and the storage of the launcher's built-in browser
- The client handles authentication itself, and **nothing is sent over the network**.
- Accounts are recognised by their **public ID** (Riot PUUID, Ubisoft user ID, Rockstar profile ID): MultiAcc never reads an email or a password.
- Games are launched by the official clients (`--launch-product` for Riot, `uplay://` for Ubisoft, `-launchTitle` for Rockstar). Anti-cheat systems (Vanguard, etc.) are not touched.

</details>

<details>
<summary><b>Roblox</b></summary>

- *Add account* opens the **official roblox.com sign-in page** in an isolated window. You sign in yourself (captcha, 2FA). MultiAcc never sees your password.
- MultiAcc keeps the resulting session cookie, encrypted, and uses it to request a one-time **launch ticket**, the same mechanism as the *Play* button on the Roblox website.
- **Selecting an account** also updates the Roblox app's own session file (`RobloxCookies.dat`, encrypted with DPAPI), so launching Roblox from a shortcut or the website uses that account too.
- **Multi-instance**: Roblox uses a Windows lock to allow a single window. MultiAcc simply **holds that lock before the first client starts**. Nothing is injected into Roblox and no Roblox file is modified.

</details>

<details>
<summary><b>Updates</b></summary>

- At startup, MultiAcc reads the `latest.json` file of the [latest release](https://github.com/khelyan2k/MultiAcc-releases/releases/latest). When a new version is available, a banner offers to install it.
- Every update is **signed**: MultiAcc checks the signature with the public key built into the app before installing anything. A modified package is rejected.
- The startup check can be turned off in *Settings → Updates*.

</details>

## Privacy and security

- **Local only**: everything is stored on your computer, in `%APPDATA%\app.multiacc.desktop`.
- **Encrypted sessions**: sessions are encrypted with **Windows DPAPI** and tied to your Windows account.
- **No passwords**: no password is ever stored, in plain text or encrypted.
- **No telemetry**: no analytics, no tracking, no account, no third-party server.
- **Clean logs**: logs (kept 7 days) never contain cookies, tickets or tokens.
- **Full deletion**: *Settings → Erase all data* removes every account, session and history entry.
- **Network requests**: MultiAcc only contacts these addresses, over HTTPS:

| Address | Purpose |
|---|---|
| `github.com/khelyan2k/MultiAcc-releases` | Update check at startup (can be turned off) |
| `www.roblox.com/login` | Roblox sign-in window |
| `users.roblox.com/v1/users/authenticated` | Roblox account name |
| `auth.roblox.com/v1/authentication-ticket`, `auth.roblox.com/v1/session/refresh` | Roblox launch ticket and session renewal |
| `games.roblox.com/v1/games/multiget-place-details` | Roblox game name |

To report a problem, use *Settings → Export logs* and send the file it creates (your user name, PC name and e-mails are masked).

Found a security issue? See [SECURITY.md](SECURITY.md).

## FAQ

<details>
<summary><b>Can I get banned for using MultiAcc?</b></summary>

MultiAcc uses the official launchers and sign-in mechanisms and never modifies games or anti-cheat systems. However, **Roblox does not officially support multi-instance**: it is optional and off by default, and using several clients to automate gameplay (farming) is against the Roblox Terms of Use. Use it at your own risk.
</details>

<details>
<summary><b>Why does the launcher close when I switch accounts?</b></summary>

Each launcher supports a single signed-in session at a time and only reads it when it starts. MultiAcc closes it, swaps the session, and the launcher uses the new account the next time it starts (Epic Games is restarted in the background right away).
</details>

<details>
<summary><b>Why does the Rockstar Games Launcher close when I save an account?</b></summary>

While it is running, the Rockstar Games Launcher locks its session files. MultiAcc closes it properly to read them. If a Rockstar game is running, saving is refused until you close it.
</details>

<details>
<summary><b>An account asks me to sign in again.</b></summary>

The session was invalidated by the platform (password change, sign-out from another device, long inactivity). Sign in again and click **Save**: MultiAcc updates the saved session.
</details>

<details>
<summary><b>Is the source code available?</b></summary>

Not at the moment. This repository hosts the official releases, documentation and release notes.
</details>

## Known limitations

- Epic Games, Riot Games, Ubisoft Connect and Rockstar Games: one signed-in account at a time per launcher (platform limitation). Close your game before switching.
- Saving a Rockstar account closes the Rockstar Games Launcher (its files are locked while it runs).
- Roblox multi-instance may stop working after a Roblox update.

## Release notes

See [CHANGELOG.md](CHANGELOG.md) or the *What's new* page inside the app.

## Credits

Developed by **[Khelyan2k](https://github.com/khelyan2k)**.
Built with [Tauri](https://tauri.app), Rust and Svelte. Brand icons from [Simple Icons](https://simpleicons.org) (CC0).

<sub>Epic Games, Riot Games, Ubisoft, Rockstar Games, Roblox and GitHub are trademarks of their respective owners. MultiAcc is an independent project and is not affiliated with, endorsed or sponsored by these companies.</sub>

## License

MultiAcc is free to download and use. See [LICENSE](LICENSE).
