# Changelog

**English** · [Français](#français)

## [1.4.0] - 2026-12-12

Account categories and game settings transfer.

### Added
- Transfer a game's settings to another account (keybinds, camera, FOV…) by right-clicking the game: Rocket League and Fortnite. A backup is made and the transfer can be undone.
- Right-click menu on each game: play, end task, open folder, favorite, settings transfer.
- Account categories, with a category or list view.
- Account search and paged list.

### Fixed
- VALORANT and other Riot games launch directly from MultiAcc: the Riot Client stays minimized instead of waiting for a click on "Play".
- No more "sign-in required" warning while a game is open.

### Security
- Riot games are launched through the Riot Client's local interface, on this PC only (127.0.0.1): nothing is sent elsewhere.

## [1.3.0] - 2026-12-09

New Epic Games Launcher, game icons and profile pictures.

### Added
- Support for the new Epic Games Launcher: account switching, installed games and launching. The previous launcher is still supported.
- Game icons, extracted automatically from their executables.
- Profile picture for each account: click the avatar to pick a letter, a number or a design from the catalog, or import an image.
- "End task" button to close an open game and quickly launch another one.
- Per-account favorites: each account can have its own favorite games, or keep the shared list.

### Improved
- Cleaner Settings: only the settings themselves remain.

### Security
- New Epic launcher: its session is copied as is into MultiAcc's encrypted vault and stays bound to this PC.

## [1.2.1] - 2026-12-05

More reliable game launching.

### Improved
- After an account switch, MultiAcc detects when the launcher has finished signing in: the Play button shows "Signing in…" and stays greyed out until then (Epic Games, Riot Games, Ubisoft Connect, Rockstar Games).
- Open games are detected live: no second game on Ubisoft Connect and Rockstar Games, which run one game at a time, and no account switch during a game.
- The Dashboard shows when a launcher is signing in an account, and greys out relaunching recent games while it is not possible.

### Fixed
- Roblox: multi-instance could turn itself off and require restarting Roblox. It now stays active as long as MultiAcc is open, even after MultiAcc restarts.

## [1.2.0] - 2026-11-28

Riot Games, Ubisoft Connect and Rockstar Games.

### Added
- Riot Games: multiple Riot accounts, one-click switching and launching League of Legends, VALORANT, TFT…
- Ubisoft Connect: multiple Ubisoft accounts, one-click switching and launching installed games.
- Rockstar Games: multiple Social Club accounts, one-click switching and launching installed games.
- Favorite games: a star to show your favorite games first.
- Customizable sidebar: platform order and hidden platforms, also applied to the Dashboard.
- Search in the list of installed games.
- "Open folder" button to access a game's install folder.

### Improved
- Clearer Dashboard: four platforms at a time, the others with the arrows.
- The Epic Games Launcher restarts in the background when switching accounts, without taking focus.
- Roblox: the selected account also applies when Roblox is launched outside MultiAcc.
- Epic games launch directly with the active account ("Play as" selector removed).
- The installer offers the choice between English and French at every manual installation, including over an existing version.

### Security
- Riot and Ubisoft accounts are recognised by their public ID: no email or password is read.

## [1.1.0] - 2026-11-27

Windows startup and automatic updates.

### Added
- Launch MultiAcc when you sign in to Windows (optional).
- Start in the background in the notification area, without opening a window.
- Notification area icon: open or quit MultiAcc.
- Automatic installation of updates (optional).

### Improved
- Memory usage kept to a minimum while MultiAcc runs in the background.

### Fixed
- The installer always offers the language choice on a new installation.
- Updating no longer overrides the language chosen in the settings.

## [1.0.0] - 2026-11-27

First public release.

### Added
- Switch Epic Games accounts in one click, without typing your credentials again.
- Installed Epic games are detected and launched with the chosen account.
- Add Roblox accounts through the official sign-in page.
- Launch Roblox or a specific game with the selected account.
- Roblox multi-instance: run several accounts at the same time (optional).
- Track and close open Roblox instances.
- History of recently played games, relaunchable in one click.
- Interface available in French and English, language chosen during installation.
- Automatic updates: MultiAcc detects new versions published on GitHub and installs them in one click.

### Improved
- Only one MultiAcc window at a time: launching the app again brings up the open window.
- Lightweight app: low memory usage and no background activity.

### Security
- Signed updates: every package is verified before it is installed.
- Sessions are encrypted locally with Windows DPAPI; no password is ever stored.
- No telemetry: only official Roblox servers and the GitHub releases page are contacted.
- All local data can be fully erased from the settings.

---

# Français

## [1.4.0] - 12/12/2026

Catégories de comptes et transfert des paramètres des jeux.

### Nouveautés
- Transfert des paramètres d'un jeu vers un autre compte (touches, caméra, FOV…) par clic droit sur le jeu : Rocket League et Fortnite. Une sauvegarde est faite et le transfert peut être annulé.
- Menu par clic droit sur chaque jeu : jouer, fin de tâche, ouvrir le répertoire, favori, transfert des paramètres.
- Catégories de comptes, avec un affichage par catégorie ou en liste.
- Recherche dans les comptes et affichage par pages.

### Corrections
- VALORANT et les autres jeux Riot se lancent directement depuis MultiAcc : le Riot Client reste réduit au lieu d'attendre un clic sur « Jouer ».
- Plus d'avertissement « connexion requise » pendant qu'un jeu est ouvert.

### Sécurité
- Le lancement des jeux Riot passe par l'interface locale du Riot Client, uniquement sur ce PC (127.0.0.1) : rien n'est envoyé ailleurs.

## [1.3.0] - 09/12/2026

Nouveau launcher Epic Games, icônes des jeux et photos de profil.

### Nouveautés
- Prise en charge du nouveau launcher Epic Games : changement de compte, jeux installés et lancement. L'ancien launcher reste pris en charge.
- Icônes des jeux, extraites automatiquement de leurs exécutables.
- Photo de profil pour chaque compte : cliquez sur l'avatar pour choisir une lettre, un chiffre ou un motif dans le catalogue, ou importer une image.
- Bouton « Fin de tâche » pour fermer un jeu ouvert et en lancer un autre rapidement.
- Favoris par compte : chaque compte peut avoir sa propre liste de jeux favoris, ou garder la liste commune.

### Améliorations
- Paramètres épurés : seuls les réglages restent affichés.

### Sécurité
- Nouveau launcher Epic : sa session est copiée telle quelle dans le coffre chiffré de MultiAcc et reste liée à ce PC.

## [1.2.1] - 05/12/2026

Lancement des jeux plus fiable.

### Améliorations
- Après un changement de compte, MultiAcc détecte quand le launcher a fini de connecter le compte : le bouton Jouer affiche « Connexion… » et reste grisé jusque-là (Epic Games, Riot Games, Ubisoft Connect, Rockstar Games).
- Les jeux ouverts sont détectés en direct : pas de second jeu sur Ubisoft Connect et Rockstar Games, qui n'en lancent qu'un à la fois, ni de changement de compte pendant une partie.
- Le Dashboard indique quand un launcher connecte un compte, et grise la relance des derniers jeux tant que ce n'est pas possible.

### Corrections
- Roblox : le multi-instance pouvait se désactiver de lui-même et obliger à relancer Roblox. Il reste maintenant actif tant que MultiAcc est ouvert, même après un redémarrage de MultiAcc.

## [1.2.0] - 28/11/2026

Riot Games, Ubisoft Connect et Rockstar Games.

### Nouveautés
- Riot Games : plusieurs comptes Riot, changement en un clic et lancement de League of Legends, VALORANT, TFT…
- Ubisoft Connect : plusieurs comptes Ubisoft, changement en un clic et lancement des jeux installés.
- Rockstar Games : plusieurs comptes Social Club, changement en un clic et lancement des jeux installés.
- Jeux favoris : une étoile pour afficher vos jeux préférés en premier.
- Barre latérale personnalisable : ordre des plateformes et plateformes masquées, aussi appliqués au Dashboard.
- Recherche dans la liste des jeux installés.
- Bouton « Ouvrir le répertoire » pour accéder au dossier d'un jeu.

### Améliorations
- Dashboard plus lisible : quatre plateformes à la fois, les suivantes avec les flèches.
- Le launcher Epic Games redémarre en arrière-plan lors d'un changement de compte, sans passer au premier plan.
- Roblox : le compte sélectionné s'applique aussi quand Roblox est lancé hors de MultiAcc.
- Les jeux Epic se lancent directement avec le compte actif (sélecteur « Jouer avec » retiré).
- L'installeur propose le choix entre français et anglais à chaque installation manuelle, y compris par-dessus une version existante.

### Sécurité
- Comptes Riot et Ubisoft reconnus par leur identifiant public : aucun e-mail ni mot de passe n'est lu.

## [1.1.0] - 27/11/2026

Démarrage avec Windows et mises à jour automatiques.

### Nouveautés
- Lancement de MultiAcc à l'ouverture de session Windows (option).
- Démarrage en arrière-plan dans la zone de notification, sans ouvrir de fenêtre.
- Icône dans la zone de notification : ouvrir MultiAcc ou le quitter.
- Installation automatique des mises à jour (option).

### Améliorations
- Mémoire réduite au minimum tant que MultiAcc fonctionne en arrière-plan.

### Corrections
- L'installeur propose toujours le choix de la langue lors d'une nouvelle installation.
- Une mise à jour ne remplace plus la langue choisie dans les paramètres.

## [1.0.0] - 27/11/2026

Première version publique.

### Nouveautés
- Changement de compte Epic Games en un clic, sans ressaisir ses identifiants.
- Détection des jeux Epic installés et lancement avec le compte choisi.
- Ajout de comptes Roblox depuis la page de connexion officielle.
- Lancement de Roblox ou d'un jeu précis avec le compte sélectionné.
- Multi-instance Roblox : plusieurs comptes ouverts en même temps (option).
- Suivi et fermeture des instances Roblox ouvertes.
- Historique des derniers jeux lancés, relançables en un clic.
- Interface disponible en français et en anglais, langue choisie dès l'installation.
- Mises à jour automatiques : MultiAcc détecte les nouvelles versions publiées sur GitHub et les installe en un clic.

### Améliorations
- Une seule fenêtre MultiAcc à la fois : relancer l'application affiche la fenêtre déjà ouverte.
- Application légère : faible consommation mémoire et aucune activité en arrière-plan.

### Sécurité
- Mises à jour signées : chaque paquet est vérifié avant son installation.
- Sessions chiffrées localement avec Windows DPAPI ; aucun mot de passe n'est enregistré.
- Aucune télémétrie : seuls les serveurs officiels de Roblox et la page des versions GitHub sont contactés.
- Suppression complète des données locales depuis les paramètres.
