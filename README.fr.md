<div align="center">

<img src="docs/logo.png" width="96" alt="Logo MultiAcc" />

# MultiAcc

**Gestionnaire de comptes Epic Games et Roblox pour Windows.**
Changez de compte en un clic, lancez plusieurs comptes Roblox en même temps. Léger, local et transparent.

[English](README.md) · **Français**

[![Dernière version](https://img.shields.io/github/v/release/khelyan2k/MultiAcc-releases?label=version&color=2f7bff)](https://github.com/khelyan2k/MultiAcc-releases/releases/latest)
[![Téléchargements](https://img.shields.io/github/downloads/khelyan2k/MultiAcc-releases/total?label=t%C3%A9l%C3%A9chargements&color=2f7bff)](https://github.com/khelyan2k/MultiAcc-releases/releases)
![Plateforme](https://img.shields.io/badge/plateforme-Windows%2010%20%7C%2011-0b0c0e)

[**Télécharger MultiAcc**](https://github.com/khelyan2k/MultiAcc-releases/releases/latest)

<img src="docs/screenshots/fr-dashboard.png" alt="Dashboard de MultiAcc" width="900" />

</div>

---

## Fonctionnalités

### Epic Games
- **Changement de compte en un clic** : connectez-vous une seule fois (2FA compris), puis changez de compte sans ressaisir vos identifiants.
- **Détection des jeux installés** : Fortnite, Rocket League et tous les jeux installés via le launcher Epic Games.
- **Jouer avec n'importe quel compte** : choisissez le compte, cliquez sur *Jouer*, MultiAcc change de compte et lance le jeu.

### Roblox
- **Plusieurs comptes** : ajout des comptes via la page de connexion officielle de Roblox.
- **Lancement de Roblox ou d'un jeu précis** avec le compte sélectionné, à partir d'un lien ou d'un ID de jeu.
- **Multi-instance (option)** : plusieurs clients Roblox ouverts en même temps, chacun avec son compte.
- **Instances ouvertes** : voyez quel compte tourne dans quel client, et fermez-les en un clic.

### Général
- Dashboard avec le compte actif de chaque plateforme et les derniers jeux lancés.
- Interface en français et en anglais, langue choisie dès l'installation.
- Notes de version intégrées (*Nouveautés*).
- **Mises à jour automatiques** : les nouvelles versions sont détectées au démarrage et installées en un clic, ou automatiquement si vous le souhaitez.
- **Démarrage avec Windows (option)** : lancement à l'ouverture de session, en arrière-plan dans la zone de notification si vous le souhaitez.
- Petit et rapide : application de ~4,5 Mo, installeur de ~1,8 Mo, aucune activité en arrière-plan.

## Captures d'écran

| Epic Games | Roblox |
|---|---|
| <img src="docs/screenshots/fr-epic.png" alt="Page Epic Games" /> | <img src="docs/screenshots/fr-roblox.png" alt="Page Roblox" /> |
| **Nouveautés** | **Paramètres** |
| <img src="docs/screenshots/fr-changelog.png" alt="Page Nouveautés" /> | <img src="docs/screenshots/fr-settings.png" alt="Page Paramètres" /> |

*Captures réalisées avec des comptes de démonstration.*

## Installation

1. Téléchargez `MultiAcc_x.y.z_x64-setup.exe` depuis la [dernière version](https://github.com/khelyan2k/MultiAcc-releases/releases/latest).
2. Lancez-le et choisissez votre langue (English ou Français).
3. MultiAcc s'installe pour votre utilisateur Windows uniquement. Aucun droit administrateur n'est nécessaire.

> **Windows SmartScreen** : l'installeur n'est pas encore signé, Windows peut afficher « Windows a protégé votre ordinateur ». Cliquez sur **Informations complémentaires → Exécuter quand même**.

**Configuration requise** : Windows 10 ou 11 (64 bits). Microsoft Edge WebView2 est installé automatiquement s'il manque.

## Fonctionnement

La transparence est essentielle pour une application qui gère des comptes de jeu. Voici exactement ce que fait MultiAcc.

### Epic Games
- Quand vous cochez *Se souvenir de moi* dans le launcher Epic Games, celui-ci garde une session chiffrée dans son propre fichier de configuration.
- MultiAcc **copie cette session** quand vous enregistrez un compte, et **la remet en place** quand vous changez : il ferme le launcher, échange la session, puis relance le launcher.
- C'est le launcher qui gère l'authentification. MultiAcc **ne voit jamais votre mot de passe** et **n'envoie rien sur le réseau** pour Epic Games.
- Les jeux sont lancés via le lien officiel `com.epicgames.launcher://`, exactement comme depuis le launcher. Les anti-triche ne sont pas touchés.

### Roblox
- *Ajouter un compte* ouvre la **page de connexion officielle de roblox.com** dans une fenêtre isolée. Vous vous connectez vous-même (captcha, 2FA). MultiAcc ne voit jamais votre mot de passe.
- MultiAcc conserve le cookie de session obtenu, chiffré, et s'en sert pour demander un **ticket de lancement** à usage unique : le même mécanisme que le bouton *Jouer* du site Roblox.
- **Multi-instance** : Roblox utilise un verrou Windows pour n'autoriser qu'une seule fenêtre. MultiAcc **détient simplement ce verrou avant le premier client**. Rien n'est injecté dans Roblox et aucun fichier Roblox n'est modifié.

## Mises à jour

Au démarrage, MultiAcc lit le fichier `latest.json` de la [dernière version](https://github.com/khelyan2k/MultiAcc-releases/releases/latest). Si une nouvelle version existe, un bandeau propose de l'installer.
Chaque mise à jour est **signée** : MultiAcc vérifie la signature avec la clé publique intégrée à l'application avant toute installation. Un paquet modifié est refusé.
La vérification au démarrage se désactive dans *Paramètres → Mises à jour*, et *Installer automatiquement* installe les mises à jour sans demander.

## Confidentialité et sécurité

- **Uniquement en local** : tout est stocké dans `%APPDATA%\app.multiacc.desktop` sur votre ordinateur.
- **Sessions chiffrées** : les sessions sont chiffrées avec **Windows DPAPI** et liées à votre compte Windows.
- **Aucun mot de passe** : aucun mot de passe n'est enregistré, ni en clair ni chiffré.
- **Aucune télémétrie** : ni statistiques, ni suivi, ni serveur tiers.
- **Requêtes réseau** : MultiAcc contacte uniquement ces adresses, en HTTPS :
  - `github.com/khelyan2k/MultiAcc-releases` (vérification des mises à jour au démarrage, désactivable dans les *Paramètres*)
  - `www.roblox.com/login` (fenêtre de connexion)
  - `users.roblox.com/v1/users/authenticated` (nom du compte)
  - `auth.roblox.com/v1/authentication-ticket` et `auth.roblox.com/v1/session/refresh` (ticket de lancement, renouvellement de session)
  - `games.roblox.com/v1/games/multiget-place-details` (nom du jeu)
- **Logs propres** : les logs (conservés 7 jours) ne contiennent jamais de cookie, de ticket ni de jeton.
- **Suppression complète** : *Paramètres → Tout effacer* supprime tous les comptes, sessions et l'historique. Retirer un compte de MultiAcc ne supprime jamais le compte lui-même.

Une faille de sécurité ? Voir [SECURITY.md](SECURITY.md).

## FAQ

**Est-ce que je risque un bannissement ?**
MultiAcc utilise les launchers et les mécanismes de connexion officiels, et ne modifie jamais les jeux ni les anti-triche. En revanche, **Roblox ne prend pas officiellement en charge le multi-instance**. Il est facultatif et désactivé par défaut, et utiliser plusieurs clients pour automatiser (farm) est interdit par les conditions d'utilisation de Roblox. À utiliser à vos risques.

**Pourquoi le launcher Epic Games redémarre-t-il à chaque changement ?**
Le launcher ne gère qu'une seule session connectée à la fois : il doit redémarrer pour charger le compte choisi.

**Un compte me demande de me reconnecter.**
La session a été invalidée par la plateforme (changement de mot de passe, déconnexion depuis un autre appareil, longue inactivité). Reconnectez-vous : MultiAcc met à jour la session enregistrée automatiquement.

**Le code source est-il disponible ?**
Pas pour le moment. Ce dépôt héberge les versions officielles, la documentation et les notes de version.

## Limites connues

- Epic Games : un seul compte connecté à la fois (limite de la plateforme). Fermez votre jeu avant de changer de compte.
- Le multi-instance Roblox peut cesser de fonctionner après une mise à jour de Roblox.

## Notes de version

Voir [CHANGELOG.md](CHANGELOG.md) ou la page *Nouveautés* dans l'application.

## Crédits

Développé par **[Khelyan2k](https://github.com/khelyan2k)**.
Réalisé avec [Tauri](https://tauri.app), Rust et Svelte. Icônes de marques : [Simple Icons](https://simpleicons.org) (CC0).

Epic Games, Roblox et GitHub sont des marques de leurs propriétaires respectifs. MultiAcc est un projet indépendant, non affilié à ces sociétés, ni approuvé ou sponsorisé par elles.

## Licence

MultiAcc est gratuit à télécharger et à utiliser. Voir [LICENSE](LICENSE).
