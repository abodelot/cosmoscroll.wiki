# Version History

## Cosmoscroll 0.5 WIP

*Gameplay*
- Levels extended
- Added 2 new end bosses
- Improved movement patterns for spaceships
- Removed secondary weapon (too confusing)
- Removed hardcore mode (useless)

*Display*
- Improved sprites for asteroids, spaceships and powerups
- Binding conflicts displayed in keyboard and joystick layout menus
- New armory menu, easier to use
- Replaced fullscreen mode with a zoomed mode (resolution x2)

*Misc*
- 4 new background musics
- Rendering performance greatly improved with vertex arrays

*Project*
- Migrated from SFML 1.6 to 2.1
- Repository migrated from SVN to git, and from googlecode to github
- c++11 compiler is now required

***

## Cosmoscroll 0.4
Released on 2012-07-22

*Gameplay*
- Killing enemies in Story Mode give credits to the player
- Collected credits can be spent in Armory Menu to upgrade the spaceship
- 6 components available for upgrades: Energy Shield, Armor, Engine, Heatsink, Laser Cannon and Plasma Cannon
- When playing in Arcade Mode, spaceship improved in Story Mode is automatically used
- 2 new enemies
- 2 "indoor" levels, with interactive decors (doors, turrets and cannons)
- Audio signal when heat level raises
- Escape no longer quit the game without confirmation (use Alt-F4 for this instead)

*Display*
- New design for the control panel
- The control panel displays a timer for each temporary power-up
- Decors and spaceships flash in red when damaged
- Parallax scrolling, with new background images
- Animation when player is destroyed
- Smoke effect improved
- Window centered on desktop at start

*Misc*
- Different background music for each level
- Added German translation
- Enable/disable vertical synchronization in settings menu
- New sound effects
- Optimized pixel-perfect collisions
- Configuration saved in your OS settings directory
- The game can be launched form any directory (you don't need to be in game directory anymore).
- Bugfix wrong md5 checksums on 64 bits platforms
- Bugfix players allowed to send score with an empty pseudo
- Dependencies included in Linux release

***

## Cosmoscroll 0.3
Publié le 2011-05-24

*Gameplay*
- Possibilité d'envoyer son score en ligne en mode Arcade
- Consultation des meilleurs scores en ligne depuis le jeu
- Difficulté progressive en mode Arcade : plus le temps avance, plus de puissants ennemis apparaissent
- Le score en mode Arcade est basé sur les points (à la place du temps du jeu)
- Ajout du mode hardcore : une fois tous les niveaux terminés, vous pouvez les recommencer avec des ennemis plus puissants
- Ennemis avec déplacement en courbe sinusoïdale
- Le joueur est immunisé contre ses propres missiles
- Ajout du bonus "double tir", suppression des malus
- 8 niveaux dans le mode Histoire
- Ajout d'un mini-boss dans les niveaux
- Correction du bug de la sensibilité du joystick/manette
- Correction du bug sur les collisions des tirs du boss de fin

*Affichage*
- Les astéroïdes tournent sur eux-mêmes
- Barre de progression du niveau courant en mode Histoire
- Mode plein écran

*Divers*
- Sons pour les armes des vaisseaux ennemis
- Interface utilisateur plus ergonomique et utilisable à la souris (boutons, sliders, cases à cocher, listes)
- Choix de la langue
- Activer/désactiver et régler le volume du son
- Activer/désactiver et régler le volume de la musique
- Régler la sensibilité du joystick/manette

***

## Cosmoscroll 0.2
Publié le 2010-03-13

*Gameplay*
- Les bonus ne bloquent plus les tirs
- Collisions pixel perfect pour le joueur
- Vaisseau du joueur conservé d'un niveau à un autre
- Les vaisseaux ennemis ne peuvent plus se tirer dessus, mais peuvent entre en collision avec un astéroïde
- 7 niveaux dans le mode histoire
- 2 nouveaux vaisseaux, plus d'armes
- 4 nouveaux bonus : Bouclier, Missile, Super banane, Stoned
- Mise en pause automatique si la fenêtre n'a plus le focus

*Affichage*
- Vrais noms des touches dans le menu de configuration du clavier (au lieu des numéros)
- Le panneau de contrôle peut être positionné en haut ou en bas de l'écran
- Défilement des étoiles moins rapide
- Sprites animés pour les vaisseaux

*Divers*
- Possibilité de prendre des captures d'écran
- Easter egg : le vaisseau dans la scène d'intro est jouable
- 1 nouvelle musique
- Réglage du volume du son et de la musique
- Jeu beaucoup plus modulaire : armes, animations et vaisseaux sont définis dans des fichiers XML facilement éditables
- Scripting XML des niveaux plus élaborés (voir la doc)
- Localisation : le jeu détecte la langue du système et est disponible en français et anglais, d'autres langues peuvent facilement être ajoutées

***

## Cosmoscroll 0.1

Première version, publié le 2008-12-17.