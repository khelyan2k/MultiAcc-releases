# Security policy

**English** · [Français](#politique-de-sécurité)

## Reporting a vulnerability

Please **do not open a public issue** for security problems.
Use GitHub's private reporting instead: **Security → Report a vulnerability** on this repository.

Include the MultiAcc version, your Windows version, the steps to reproduce and the potential impact. You will get an answer as soon as possible, and a fix will be published in a new release.

## What MultiAcc protects

- Saved sessions (Epic Games, Riot Games, Ubisoft Connect and Rockstar Games launcher sessions, Roblox session cookie) are encrypted with Windows DPAPI, tied to your Windows user account.
- Accounts are recognised by their public ID only: no email or password is read.
- For the new Epic Games Launcher, the session entry of the Windows Credential Manager is copied as is into the encrypted vault, never read or logged.
- No password is ever stored.
- Network requests are limited to official Roblox HTTPS endpoints and the GitHub releases page (update check). Nothing is sent for Epic Games, Riot Games, Ubisoft Connect or Rockstar Games.
- Games, launchers and anti-cheat systems are never modified or bypassed.
- Updates are signed; a package whose signature does not match the key built into the app is rejected.
- Logs never contain cookies, tickets or tokens.

## Limits

DPAPI protects your data against other Windows users and offline disk access. Like any local application, it cannot protect against malware already running under your own Windows session. Keep Windows and your antivirus up to date, and only download MultiAcc from the [official releases page](https://github.com/khelyan2k/MultiAcc-releases/releases).

---

# Politique de sécurité

## Signaler une vulnérabilité

Merci de **ne pas ouvrir d'issue publique** pour un problème de sécurité.
Utilisez le signalement privé de GitHub : **Security → Report a vulnerability** sur ce dépôt.

Indiquez la version de MultiAcc, votre version de Windows, les étapes pour reproduire et l'impact possible. Une réponse vous sera apportée au plus vite, et la correction sera publiée dans une nouvelle version.

## Ce que MultiAcc protège

- Les sessions enregistrées (sessions des launchers Epic Games, Riot Games, Ubisoft Connect et Rockstar Games, cookie de session Roblox) sont chiffrées avec Windows DPAPI, liées à votre compte Windows.
- Les comptes sont reconnus uniquement par leur identifiant public : aucun e-mail ni mot de passe n'est lu.
- Pour le nouveau launcher Epic Games, l'entrée de session du Gestionnaire d'identifiants Windows est copiée telle quelle dans le coffre chiffré, jamais lue ni journalisée.
- Aucun mot de passe n'est jamais enregistré.
- Les requêtes réseau se limitent aux adresses HTTPS officielles de Roblox et à la page des versions GitHub (mises à jour). Rien n'est envoyé pour Epic Games, Riot Games, Ubisoft Connect ou Rockstar Games.
- Les jeux, launchers et anti-triche ne sont jamais modifiés ni contournés.
- Les mises à jour sont signées ; un paquet dont la signature ne correspond pas à la clé intégrée est refusé.
- Les logs ne contiennent jamais de cookie, de ticket ni de jeton.

## Limites

DPAPI protège vos données contre les autres utilisateurs Windows et l'accès hors ligne au disque. Comme toute application locale, il ne peut pas protéger contre un logiciel malveillant déjà actif dans votre propre session Windows. Gardez Windows et votre antivirus à jour, et téléchargez MultiAcc uniquement depuis la [page officielle des versions](https://github.com/khelyan2k/MultiAcc-releases/releases).
