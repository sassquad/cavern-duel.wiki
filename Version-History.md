Releases from 1.40 onwards are on the [releases page](https://github.com/sassquad/cavern-duel/releases), with downloads and notes.

## The game

### 1.44 (1 December 2026)

- Choose your own keys: click Keys on the main menu, then Change keys, and each player presses their five keys in turn. They're kept for next time. See [Choosing your own keys](How-to-Play#choosing-your-own-keys).
- Q switches the sound off and on again (Quiet). S no longer does anything, so it can be chosen as a key, for WASD.
- When the sound comes back on, it no longer plays a sound held while the game was quiet. The sound also comes back on when you leave the game with Quiet on.
- Can play network games with 1.43.

### 1.43 (30 November 2026)

- Caves without walls all round their edge can be played: the edge of the cave stops players and their shots, as a wall does. Walking or firing off the edge used to return to the desktop.
- Fixed the first square of a cave with no objects placed in it being emptied at the start of each game, which also returned to the desktop if a player walked onto it.
- Tab during a game asks before returning to the menu. In a network game, both machines pause while the player who pressed Tab decides.
- The release includes an 800K floppy disc image.
- A network game needs 1.43 on both machines.

### 1.42 (17 November 2026)

- The game is shown in the desktop's own screen mode, as big as fits while keeping it sharp, instead of changing to mode 12. The desktop's colours are left alone. See [[Screen Modes]].
- Can play network games with 1.40 and 1.41.

### 1.41 (12 November 2026)

- When hosting a home network game in RPCEmu, the game asks the other player to type your computer's address, rather than showing the emulator's own address, which they can't use.
- Can play network games with 1.40.

### 1.40 (7 November 2026)

- Play over the internet, as well as on a home network: after clicking Host, press I and pass on the four-letter room code.
- Join accepts a machine's name as well as its numeric address.
- Network games stay at full speed on slower connections.
- The settings and cave the host sends are checked before they're used.

### 1.30 (3 November 2026)

- Network play, with Host and Join buttons on the menu. The host's settings and cave are sent to the other player.
- The game keeps a steadier speed.
- The desktop front end moved to Dr Wimp 5.04.
- Only Select on the icon bar icon starts the game. Adjust opens the menu, as Menu does.

### 1.271 (26 February 2011)

Fixed bugs from the 1.26 code clean-up: player 2's shots not showing correctly, or at all when on the same screen as player 1; player 2's shield display; and an error when using a held weapon. Also fixed the laptop + and = keys in VirtualRPC.

### 1.27 (19 February 2011)

- The magic map, requested many moons ago.
- Minor presentation changes.

### 1.26 (17 January 2010)

- The 16-colour palette files are gone; colours are set directly, so the desktop no longer turns strange colours.
- Code clean-up, removing GOTOs and GOSUBs.

### 1.25 (12 November 2007)

- The sound modules are 26/32-bit neutral, so the game works on 32-bit RISC OS.

### 1.24 (20 October 2007)

- The desktop front end uses Dr Wimp 4.70.
- Laptop-friendly keys for player 2.
- Refinements to loading, the wimpslot and the sound modules.

### 1.23 (2 September 2006)

- Fixed keys stalling under VirtualRPC-SE.
- Reformatted the help.

### 1.22 (4 December 1997)

The final 1990s release, using refinements from the demo version, such as timing loops and a better program loop.

### 1.21 (20 January 1996)

The cave file type changed from &020 to &022, as &020 clashed with !GZip.

### 1.15 to 1.20 (September 1995)

- Speed-ups throughout.
- A sword-shaped mouse pointer on the menu.
- Fades on the menu.
- A desktop front end, then the first fully multitasking version.
- Caves can be loaded by dragging them to the icon bar.

### 1.10 (4 June 1995)

- A new menu with Load Map, instructions and Quit.
- The game moved from mode 15 to mode 12, making it enormously faster.
- The cave designer became a separate application.

### 1.00 (31 August 1994)

The first version, in mode 15, which was very slow even on an ARM3. It had no teleports or staircases.

## The cave editor

### 1.38 (3 November 2026)

- Desktop code rewritten using Dr Wimp 5.04, so windows no longer open off the screen.
- Holding down Select or Adjust keeps drawing as the mouse moves.
- Only Select on the icon bar icon opens the editor. Adjust opens the menu, as Menu does.

### 1.37 (4 December 1997)

Fixed a bug in the map window. Final 1990s release.

### 1.36 (August 1997)

Better draw and erase icons at startup.

### 1.35 (21 January 1996)

The first release, once the staircase teleports and map window worked.

### 1.00 to 1.34 (1994–1996)

The editor began as !MapDesign in 1994, using a separate file for every screen and the cursor keys. It gained the single cave file, the mouse, a desktop version, and staircase destinations, which took the longest to get right.
