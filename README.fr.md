<div align="center">

<img src="docs/logo.png" width="96" alt="Logo MultiAcc" />

# MultiAcc

**Tous vos comptes de jeu au même endroit, sur Windows.**
Changez de compte Epic Games, Riot Games, Ubisoft Connect, Rockstar Games et Roblox en un clic,
et lancez plusieurs comptes Roblox en même temps.

[English](README.md) · **Français**

[![Dernière version](https://img.shields.io/github/v/release/khelyan2k/MultiAcc-releases?label=version&color=2f7bff)](https://github.com/khelyan2k/MultiAcc-releases/releases/latest)
[![Téléchargements](https://img.shields.io/github/downloads/khelyan2k/MultiAcc-releases/total?label=t%C3%A9l%C3%A9chargements&color=2f7bff)](https://github.com/khelyan2k/MultiAcc-releases/releases)
![Windows 10 | 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0b0c0e)
![Gratuit](https://img.shields.io/badge/prix-gratuit-0b0c0e)

### [⬇ Télécharger MultiAcc](https://github.com/khelyan2k/MultiAcc-releases/releases/latest)

<sub>Windows 10/11 64 bits · installeur d'environ 2 Mo · aucun droit administrateur requis</sub>

<br />

<img src="docs/demo-fr.gif" alt="Démonstration de MultiAcc : dashboard, plateformes et paramètres" width="900" />

</div>

---

## Sommaire

- [Pourquoi MultiAcc](#pourquoi-multiacc)
- [Plateformes prises en charge](#plateformes-prises-en-charge)
- [Fonctionnalités](#fonctionnalités)
- [Captures d'écran](#captures-décran)
- [Installation](#installation)
- [Prise en main](#prise-en-main)
- [Fonctionnement](#fonctionnement)
- [Confidentialité et sécurité](#confidentialité-et-sécurité)
- [FAQ](#faq)
- [Limites connues](#limites-connues)
- [Notes de version](#notes-de-version) · [Crédits](#crédits) · [Licence](#licence)

## Pourquoi MultiAcc

- **Un clic au lieu de se déconnecter et se reconnecter** : connectez-vous une seule fois par compte (2FA compris), puis changez quand vous voulez.
- **Vos identifiants restent à vous** : MultiAcc ne voit et n'enregistre jamais de mot de passe. Les sessions sont chiffrées sur votre PC avec Windows DPAPI.
- **Uniquement les mécanismes officiels** : les jeux sont lancés par les launchers officiels. Aucun fichier de jeu, anti-triche ou protection n'est modifié ni contourné.
- **Léger et discret** : application d'environ 5 Mo, aucune activité en arrière-plan, launchers redémarrés sans passer au premier plan.

## Plateformes prises en charge

| Plateforme | Changement de compte | Jeux installés | Points forts |
|---|:---:|:---:|---|
| **Epic Games** | ✅ | ✅ | Fortnite, Rocket League… Nouveau et ancien launcher Epic Games |
| **Riot Games** | ✅ | ✅ | League of Legends, VALORANT, Teamfight Tactics et les autres jeux Riot |
| **Ubisoft Connect** | ✅ | ✅ | Tous les jeux installés via Ubisoft Connect |
| **Rockstar Games** | ✅ | ✅ | Comptes Social Club, GTA V, Red Dead Redemption 2… |
| **Roblox** | ✅ | ✅ | Plusieurs comptes **et plusieurs clients en même temps** (multi-instance en option) |

## Fonctionnalités

**Comptes**
- Changement de compte en un clic sur chaque plateforme, le compte actif est toujours affiché.
- **Photos de profil** : cliquez sur l'avatar d'un compte pour choisir une lettre, un chiffre ou un motif du catalogue, ou importer une image.
- **Catégories** en cartes (un clic ouvre la catégorie), **comptes favoris** en premier, ordre personnalisé ou tri par nom / utilisation récente, recherche, pages et **menu clic droit** sur chaque compte.
- Renommez ou retirez un compte à tout moment. Retirer un compte de MultiAcc **ne supprime jamais le vrai compte**, seulement ses données locales.
- Le Dashboard affiche le compte actif de chaque plateforme (quatre à la fois, les suivantes avec les flèches) et vos derniers jeux lancés.

**Jeux**
- Jeux installés détectés automatiquement pour chaque plateforme, avec leur vraie icône (tirée de l'exécutable du jeu) et une recherche.
- **Jouer** lance le jeu avec le compte actif ; **Ouvrir le répertoire** ouvre son dossier d'installation.
- Les **jeux favoris** (étoile) s'affichent toujours en premier : une liste commune, ou une liste par compte.
- **Fin de tâche** ferme un jeu ouvert en un clic, pour en lancer un autre rapidement.
- **Clic droit sur un jeu** pour le lancer, le fermer, ouvrir son dossier, l'ajouter aux favoris ou gérer **ses paramètres par compte** (touches, caméra, FOV…) : Rocket League, Fortnite et VALORANT, avec sauvegarde et annulation.
- **Mode graphique Windows** (économie d'énergie / hautes performances) et **langue du jeu** depuis ce même clic droit, et un bouton **Ouvrir / Fermer** pour chaque launcher.
- **Fenêtre Paramètres du jeu** (clic droit sur un jeu) : profils de réglages, application à n'importe quel compte, transfert d'un compte à l'autre, et export / import en fichier.
- **Jouer** reste grisé (« Connexion… ») pendant que le launcher connecte le compte, et pendant une partie sur les launchers qui ne lancent qu'un jeu à la fois. La détection lit l'état du launcher lui-même : elle s'adapte à chaque PC.

**Roblox**
- Comptes ajoutés via la **page de connexion officielle de roblox.com** (captcha et 2FA gérés par Roblox).
- Lancement de Roblox ou d'un jeu précis, à partir d'un lien ou d'un ID, avec le compte sélectionné.
- Le compte sélectionné s'applique aussi quand Roblox est lancé hors de MultiAcc (raccourci, site web).
- **Multi-instance (option)** : plusieurs clients Roblox ouverts en même temps, chacun avec son compte, et la liste des instances ouvertes.

**Application**
- Interface en français et en anglais, choisie dans l'installeur et modifiable dans les *Paramètres*.
- **Barre latérale personnalisable** : ordre des plateformes et plateformes masquées.
- **Mises à jour automatiques**, signées et vérifiées ; installation automatique en option.
- **Démarrage avec Windows (option)**, en arrière-plan dans la zone de notification si vous le souhaitez.
- Notes de version intégrées (*Nouveautés*).

## Captures d'écran

| Dashboard | Nouveautés |
|:---:|:---:|
| <img src="docs/screenshots/fr-dashboard.png" alt="Dashboard" /> | <img src="docs/screenshots/fr-changelog.png" alt="Page Nouveautés" /> |
| **Epic Games** | **Riot Games** |
| <img src="docs/screenshots/fr-epic.png" alt="Page Epic Games" /> | <img src="docs/screenshots/fr-riot.png" alt="Page Riot Games" /> |
| **Ubisoft Connect** | **Rockstar Games** |
| <img src="docs/screenshots/fr-ubisoft.png" alt="Page Ubisoft Connect" /> | <img src="docs/screenshots/fr-rockstar.png" alt="Page Rockstar Games" /> |
| **Roblox** | **Paramètres** |
| <img src="docs/screenshots/fr-roblox.png" alt="Page Roblox" /> | <img src="docs/screenshots/fr-settings.png" alt="Page Paramètres" /> |

<p align="center"><sub>Captures réalisées avec des comptes de démonstration.</sub></p>

## Installation

1. Téléchargez `MultiAcc_x.y.z_x64-setup.exe` depuis la [dernière version](https://github.com/khelyan2k/MultiAcc-releases/releases/latest).
2. Lancez-le et choisissez votre langue (**Français** ou **English**).
3. MultiAcc s'installe pour votre utilisateur Windows uniquement, sans droits administrateur.

> [!NOTE]
> L'installeur n'est pas encore signé numériquement : Windows SmartScreen peut afficher *« Windows a protégé votre ordinateur »*. Cliquez sur **Informations complémentaires → Exécuter quand même**.

**Configuration requise** : Windows 10 ou 11 (64 bits). Microsoft Edge WebView2 est installé automatiquement s'il manque.

**Mise à jour** : MultiAcc vérifie au démarrage si une nouvelle version existe et l'installe en un clic (ou automatiquement, voir *Paramètres → Mises à jour*). Vos comptes et réglages sont conservés.

**Désinstallation** : *Paramètres Windows → Applications → MultiAcc → Désinstaller*. Pour effacer aussi vos comptes enregistrés, utilisez d'abord *Paramètres → Effacer toutes les données* dans MultiAcc.

## Prise en main

**Epic Games, Riot Games, Ubisoft Connect, Rockstar Games**
1. Connectez-vous dans le launcher officiel en cochant *Se souvenir de moi* / *Rester connecté*.
2. Ouvrez la page de la plateforme dans MultiAcc, donnez un nom au compte dans le bandeau en haut et cliquez sur **Enregistrer**.
3. Pour ajouter un autre compte, cliquez sur **Ajouter un compte** : MultiAcc déconnecte le launcher (le compte enregistré garde sa session), puis recommencez les étapes 1 et 2.
4. Cliquez sur **Utiliser** sur un compte pour changer. Le launcher l'utilise à son prochain démarrage, ou quand vous lancez un jeu depuis MultiAcc.

**Roblox**
1. Cliquez sur **Ajouter un compte** et connectez-vous sur la page officielle de Roblox qui s'ouvre.
2. Cliquez sur **Sélectionner** sur un compte, puis sur **Ouvrir Roblox** ou collez le lien d'un jeu.
3. Pour plusieurs comptes en même temps, activez *Multi-instance* dans les *Paramètres*, puis utilisez **Nouvelle instance**.

## Fonctionnement

La transparence est essentielle pour une application qui gère des comptes de jeu. Voici exactement ce que fait MultiAcc.

<details>
<summary><b>Epic Games</b></summary>

- **Nouveau launcher Epic Games** : sa session est gardée dans `auth\access-token-prod.dpapi` (chiffré par Windows) et dans une entrée du Gestionnaire d'identifiants Windows. MultiAcc les copie quand vous enregistrez un compte et les remet en place quand vous changez. Les jetons restent liés à la clé de ce PC : rien n'est contourné.
- **Ancien launcher** : quand vous cochez *Se souvenir de moi*, il garde une session chiffrée dans son propre fichier de configuration (`GameUserSettings.ini`).
- MultiAcc **copie cette session** quand vous enregistrez un compte, et **la remet en place** quand vous changez : il ferme le launcher, échange la session, puis redémarre le launcher en arrière-plan.
- L'authentification est faite par le launcher lui-même. MultiAcc **ne voit jamais votre mot de passe** et **n'envoie rien sur le réseau** pour Epic Games.
- Les jeux sont lancés via le lien officiel `com.epicgames.launcher://`, exactement comme depuis le launcher.

</details>

<details>
<summary><b>Riot Games, Ubisoft Connect et Rockstar Games</b></summary>

- Même principe qu'Epic Games : MultiAcc copie les fichiers de session *Rester connecté* du client et les remet en place quand vous changez :
  - Riot Games : `RiotGamesPrivateSettings.yaml`
  - Ubisoft Connect : `user.vdat` et `ConnectSecureStorage.dat`
  - Rockstar Games : le profil Social Club, `autosignin.dat` et le stockage du navigateur intégré au launcher
- Le client gère lui-même l'authentification, et **rien n'est envoyé sur le réseau**.
- Les comptes sont reconnus par leur **identifiant public** (PUUID Riot, ID utilisateur Ubisoft, ID de profil Rockstar) : MultiAcc ne lit jamais d'e-mail ni de mot de passe.
- Les jeux sont lancés par les clients officiels (`--launch-product` pour Riot, `uplay://` pour Ubisoft, `-launchTitle` pour Rockstar). Les anti-triche (Vanguard, etc.) ne sont pas touchés.

</details>

<details>
<summary><b>Roblox</b></summary>

- *Ajouter un compte* ouvre la **page de connexion officielle de roblox.com** dans une fenêtre isolée. Vous vous connectez vous-même (captcha, 2FA). MultiAcc ne voit jamais votre mot de passe.
- MultiAcc garde le cookie de session obtenu, chiffré, et s'en sert pour demander un **ticket de lancement** à usage unique, le même mécanisme que le bouton *Jouer* du site Roblox.
- **Sélectionner un compte** met aussi à jour le fichier de session de l'application Roblox (`RobloxCookies.dat`, chiffré avec DPAPI) : lancer Roblox depuis un raccourci ou le site utilise alors ce compte.
- **Multi-instance** : Roblox utilise un verrou Windows pour n'autoriser qu'une seule fenêtre. MultiAcc **garde simplement ce verrou avant le lancement du premier client**. Rien n'est injecté dans Roblox et aucun fichier de Roblox n'est modifié.

</details>

<details>
<summary><b>Mises à jour</b></summary>

- Au démarrage, MultiAcc lit le fichier `latest.json` de la [dernière version](https://github.com/khelyan2k/MultiAcc-releases/releases/latest). Quand une nouvelle version est disponible, un bandeau propose de l'installer.
- Chaque mise à jour est **signée** : MultiAcc vérifie la signature avec la clé publique intégrée à l'application avant d'installer quoi que ce soit. Un paquet modifié est refusé.
- La vérification au démarrage peut être désactivée dans *Paramètres → Mises à jour*.

</details>

## Confidentialité et sécurité

- **Uniquement en local** : tout est enregistré sur votre ordinateur, dans `%APPDATA%\app.multiacc.desktop`.
- **Sessions chiffrées** : les sessions sont chiffrées avec **Windows DPAPI** et liées à votre compte Windows.
- **Aucun mot de passe** : aucun mot de passe n'est jamais enregistré, ni en clair ni chiffré.
- **Aucune télémétrie** : pas de statistiques, pas de pistage, pas de compte, pas de serveur tiers.
- **Logs propres** : les logs (conservés 7 jours) ne contiennent jamais de cookie, de ticket ni de jeton.
- **Suppression complète** : *Paramètres → Effacer toutes les données* supprime tous les comptes, sessions et l'historique.
- **Requêtes réseau** : MultiAcc contacte uniquement ces adresses, en HTTPS :

| Adresse | Rôle |
|---|---|
| `github.com/khelyan2k/MultiAcc-releases` | Vérification des mises à jour au démarrage (désactivable) |
| `www.roblox.com/login` | Fenêtre de connexion Roblox |
| `users.roblox.com/v1/users/authenticated` | Nom du compte Roblox |
| `auth.roblox.com/v1/authentication-ticket`, `auth.roblox.com/v1/session/refresh` | Ticket de lancement et renouvellement de session Roblox |
| `games.roblox.com/v1/games/multiget-place-details` | Nom du jeu Roblox |

Pour signaler un problème, utilisez *Paramètres → Exporter les journaux* et envoyez le fichier créé (nom d'utilisateur, nom du PC et e-mails masqués).

Un problème de sécurité ? Consultez [SECURITY.md](SECURITY.md#politique-de-sécurité).

## FAQ

<details>
<summary><b>Est-ce que je risque un bannissement ?</b></summary>

MultiAcc utilise les launchers et mécanismes de connexion officiels et ne modifie jamais les jeux ni les anti-triche. En revanche, **Roblox ne prend pas officiellement en charge le multi-instance** : il est optionnel et désactivé par défaut, et utiliser plusieurs clients pour automatiser le jeu (farm) est interdit par les conditions d'utilisation de Roblox. À utiliser à vos risques.
</details>

<details>
<summary><b>Pourquoi le launcher se ferme quand je change de compte ?</b></summary>

Chaque launcher ne gère qu'une session connectée à la fois et ne la lit qu'à son démarrage. MultiAcc le ferme, échange la session, et le launcher utilise le nouveau compte à son prochain démarrage (Epic Games est relancé tout de suite en arrière-plan).
</details>

<details>
<summary><b>Pourquoi le Rockstar Games Launcher se ferme quand j'enregistre un compte ?</b></summary>

Tant qu'il est ouvert, le Rockstar Games Launcher verrouille ses fichiers de session. MultiAcc le ferme proprement pour pouvoir les lire. Si un jeu Rockstar est lancé, l'enregistrement est refusé jusqu'à sa fermeture.
</details>

<details>
<summary><b>Un compte me demande de me reconnecter.</b></summary>

La session a été invalidée par la plateforme (changement de mot de passe, déconnexion depuis un autre appareil, longue inactivité). Reconnectez-vous et cliquez sur **Enregistrer** : MultiAcc met à jour la session enregistrée.
</details>

<details>
<summary><b>Le code source est-il disponible ?</b></summary>

Pas pour le moment. Ce dépôt héberge les versions officielles, la documentation et les notes de version.
</details>

## Limites connues

- Epic Games, Riot Games, Ubisoft Connect et Rockstar Games : un seul compte connecté à la fois par launcher (limite des plateformes). Fermez votre jeu avant de changer de compte.
- Enregistrer un compte Rockstar ferme le Rockstar Games Launcher (ses fichiers sont verrouillés tant qu'il tourne).
- Le multi-instance Roblox peut cesser de fonctionner après une mise à jour de Roblox.

## Notes de version

Consultez [CHANGELOG.md](CHANGELOG.md#français) ou la page *Nouveautés* dans l'application.

## Crédits

Développé par **[Khelyan2k](https://github.com/khelyan2k)**.
Réalisé avec [Tauri](https://tauri.app), Rust et Svelte. Icônes des marques : [Simple Icons](https://simpleicons.org) (CC0).

<sub>Epic Games, Riot Games, Ubisoft, Rockstar Games, Roblox et GitHub sont des marques de leurs propriétaires respectifs. MultiAcc est un projet indépendant, sans lien avec ces entreprises, ni approuvé ou sponsorisé par elles.</sub>

## Licence

MultiAcc est gratuit à télécharger et à utiliser. Voir [LICENSE](LICENSE).
