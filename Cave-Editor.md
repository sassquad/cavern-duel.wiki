`!CavernEd` is a multitasking desktop editor for making your own caves, and for looking at the ones included with the game.

![The cave editor: a screen being drawn with walls, items and a player, the Map window below it and the Game Icons window to the right](https://raw.githubusercontent.com/sassquad/cavern-duel/main/docs/images/editor.png)

## Opening a cave

Double-click `!CavernEd`, then drag a cave file to its icon on the icon bar. Caves are in the game's `Screens` folder: Shift double-click `!CavenDuel` to open it. **CaveFile** is a nearly empty cave to start from.

Some of the included caves, such as Complex and MontMyrder, are protected. You can look at them, but not change or save them.

## A cave's layout

A cave is 32 screens, 8 across and 4 down. Each screen is a grid of 16 by 16 squares, and walking off one side of a screen takes you onto the next.

## The three windows

**The editor window** shows the screen you're editing. Its title gives that screen's position, such as `Map (4,1)`. Select draws with the draw icon and Adjust with the erase icon. Hold either button down to keep drawing as you move the mouse; this goes around staircases and players, which need a click of their own to replace. Menu over this window has **Info** and **Save**.

**The Map window** shows all 32 screens. Click one to edit it.

**The Game Icons window** has everything you can draw with. Click an icon with Select to make it the draw icon, or with Adjust to make it the erase icon. The current pair are shown at the bottom. To start with, the draw icon is a stone block and the erase icon is a grey path.

![The Game Icons window](images/game-icons.png)

## The icons

**Path icons**, from left to right, going down:

| Icon | |
| --- | --- |
| Grey path | An ordinary path |
| Grey paved | An ordinary path |
| Brown tile | An ordinary, but prettier, path |
| Purple path | Nothing is placed on it at random, so it stays bare |
| Disguised path | Looks like a wall, but isn't |
| Null path | Nothing at all is placed on it. Use it to fill the space around oddly shaped caves, so that items and teleports can't land out of reach. Complex and MontMyrder use it |

**Item icons**: shield, apple, fish, sandwich, red potion (energy) and green potion (random teleport). Weapons aren't drawn in the editor; the game scatters them itself.

**Wall icons**: four walls, which all act the same.

**Teleports**: a magic teleport, which takes you somewhere random, and a staircase, which takes you to a place you choose.

**Players**: where each player starts. There can only be one of each, so placing one again moves it. Put them as far apart as you can: it's more fun finding each other.

## Setting a staircase's destination

1. Place the staircase, and keep it as the draw icon.
2. Double-click the staircase. The Game Icons window is replaced by one showing the destination, and a purple cursor in the editor window marks it.
3. Click in the editor window to move the destination, or use the arrows in the window. You can choose another screen in the Map window.
4. Click **OK** to keep it, or **Cancel** to put it back where it was. The destination must be on a path; if it isn't, the editor says so and lets you try again.

## Design tips

- Save your work often.
- Don't make many single squares enclosed in stone. A teleport could send a player there.
- Make bonus rooms, full of goodies, hard to reach. Complex is a good example.
- A wall around the outside of your cave isn't needed: since version 1.43 the edge of the cave stops players and shots, as a wall does. Older versions of the game return to the desktop if a player walks off the edge.
- Playtest your cave. The editor can't spot every mistake.

## Playing your cave

Save it into the game's `Screens` folder and choose it with **Load cave** on the game's main menu, or drag it to the game's icon on the icon bar. To play it on two machines, only the host needs it; the cave is sent to the other player.

Caves you make are yours to share, but not to sell.
