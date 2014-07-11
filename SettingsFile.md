# Settings file

Cosmoscroll uses a simple INI file for saving player settings and progression. This file is located in your application settings directory, using your operating system's convention:

OS      | File location
--------|--------------
Windows | Application Data/cosmoscroll/cosmoscroll.ini
Linux   | ~/.config/cosmoscroll/cosmoscroll.ini
Mac OS  | ~/Library/Application Support/cosmoscroll/cosmoscroll.ini

If you don't want Cosmoscroll to save your configuration in this directory, you can set another location for saving this file, using the `-config` option in command line (see also [[CommandLineArguments]]).

If you want to reset the game, simply delete this file, a new one will be created next time you launch the game.
Take note you will lost your whole configuration (scores, level  progression, settings, etc.) by deleting this file.

## File structure

The entries in the INI file are:

```ini
[Audio]
enable_music = 0  # enable (1) or disable (0) music
enable_sound = 1  # enable (1) or disable (0) sound effects
music_volume = 50 # [0:100]
sound_volume = 50 # [0:100]

[Joystick]
cooler = 2       # button id
laser = 6        # button id
missile = 3      # button id
pause = 1        # button id
sensitivity = 50 # joystick deadzone

[Keyboard]
cooler = 37      # key id
laser = 57       # key id
missile = 0      # key id
move_down = 74   # key id
move_left = 71   # key id
move_right = 72  # key id
move_up = 73     # key id

[Player]
arcade_highscore = 465   # player's high score in arcade mode
credits = 179            # credits collected in story mode
current_level = 5        # last played level (default selection)
last_unlocked_level = 8  # last reached level
lvl_engine = 2           # engine level
lvl_heatsink = 2         # heatsink level
lvl_hull = 3             # hull level
lvl_laser = 3            # laser canon level
lvl_shield = 3           # shield level

[Settings]
language = fr    # language file (resources/lang/{language}.lang)
panel_on_top = 1 # show control panel on top (1) or bottom (0)

[Window]
width = 640   # window's width resolution
height = 480  # window's height resolution
vsync = 0     # enable (0) or disable (1) vertical synchronization
```