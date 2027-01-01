# Pixel Rig: playable demo

A third-person dungeon crawl with characters carved from 2D pixel art. Play alone, or together with up to five players.

**[Download the latest version](https://github.com/jacobscott7071-graming/TreasureDemo/releases/latest)** (Windows 10 or 11, 64 bit)

1. Download the `PixelRig-...-windows.zip` file, unzip it, and run `PixelRig.exe`.
2. The build is not signed, so Windows may say it protected your PC: choose "More info", then "Run anyway".

## Playing together

Everyone needs the same version.

1. One player: **Multiplayer**, choose a class, **Host a game**. If Windows asks about the firewall, allow it.
2. The others: **Multiplayer**, choose a class. On the same network the game shows up in the list. Otherwise type the host's code, which the host sees by pressing Esc.

Over the internet the host's router has to let the game in. The game asks it to by itself, and Esc tells the host whether that worked. If it did not, forward UDP port 24690 to the host's computer, or have everyone join one virtual network such as Tailscale or ZeroTier.

The code is the host's address written short: give it only to people you want to have it.

Controls and more are in the `README.txt` inside the zip.
