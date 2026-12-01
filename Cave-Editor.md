`!CavernEd` is the cave editor that comes with Cavern Duel. It's a multitasking desktop program for designing your own caves (cave files) and looking at the ones included with the game.

![The cave editor: a screen being drawn with walls, items and a player, the Map window below it and the Game Icons window to the right](https://raw.githubusercontent.com/sassquad/cavern-duel/main/docs/images/editor.png)

## Pages in this section

- **Cave Editor** (this page): starting the editor, its windows and menus, and a first cave.
- [[Editor Icons]]: every path, item, wall, teleport and player icon, and what it does in the game.
- [[Staircase Teleports]]: placing staircases and choosing where they lead.
- [[Designing Caves]]: hints, tips and the rules a cave has to follow.
- [[Saving and Sharing Caves]]: saving, playing your cave, protected caves and file types.
- [[Cave File Format]]: what's inside a cave file, for the curious.

## Starting the editor

Copy `!CavernEd` to a writable disc first. You can't save caves inside a read-only archive or on a CD-ROM.

Double-click `!CavernEd`. Its icon appears on the right of the icon bar.

- **A new cave:** click the icon with Select.
- **An existing cave:** drag a cave file to the icon. While the editor is running, double-clicking a cave file opens it in the editor too. (When it isn't, double-clicking a cave file starts the game.)

The game's caves are in its `Screens` folder: hold Shift and double-click `!CavenDuel` to open it. **CaveFile** is a nearly empty cave to start from.

If you open a cave while the current one has unsaved changes, the editor asks first.

## The icon bar menu

![The icon bar menu: Info, Instructions and Quit](images/editor/iconbar-menu.png)

Click Menu (or Adjust) on the icon:

| Item | What it does |
| --- | --- |
| Info | The editor's version and authors |
| Instructions | Opens the editor's own help file |
| Quit | Quits the editor, asking first if there are unsaved changes |

![The Info window: !CavernEd, Designer for Cavern Duel, by Stephen and Graeme Scott, version 1.38](images/editor/info.png)

## The three windows

A cave is 32 screens, 8 across and 4 down. Each screen is a grid of 16 by 16 squares, and walking off one side of a screen in the game takes you onto the next.

### The editor window

The large window shows one screen of the cave. Its title gives that screen's position on the map: `Map (0,0)` is the bottom-left screen and `Map (7,3)` the top-right.

- **Select** draws with the draw icon, and **Adjust** with the erase icon.
- **Hold a button down** to keep drawing as you move the mouse. Staircases and players aren't drawn over this way: they need a click of their own to replace.
- **Menu** gives **Info** and **Save** (see [[Saving and Sharing Caves]]).

### The Map window

The Map window shows all 32 screens as buttons, 8 across and 4 down, with the bottom-left one being screen (0,0). Click one to show it in the editor window. The button for the screen you're on stays pressed in.

### The Game Icons window

![The Game Icons window](images/game-icons.png)

Everything you can draw with, in groups: paths, items, walls, teleports and players. Click an icon with **Select** to make it the draw icon, or with **Adjust** to make it the erase icon. The pair you're using are shown at the bottom, next to **Draw** and **Erase**. To start with, the draw icon is a stone wall and the erase icon is a grey path. [[Editor Icons]] describes each one.

This window is replaced by the staircase window while you set a [[staircase's destination|Staircase Teleports]].

## Your first cave

1. Click the editor's icon for a new cave, or open **CaveFile**.
2. Draw walls round your paths with Select, and rub out mistakes with Adjust.
3. Click other screens in the Map window to carry on there. Leave gaps in the walls between screens, or players won't get from one to the next.
4. Place the two players: click a player icon, then click a plain grey path square. Put them far apart.
5. Add a few staircases, if you like, and set where each leads.
6. Save the cave into the game's `Screens` folder, then choose it with **Load cave** on the game's main menu, and play it.

## Problems

- **The editor is slow to redraw** if you drag another window across the editor window. Try not to, on older machines especially.
- **Changing screen mode while it's running** can upset the icons' appearance on some machines. It's untidy but harmless.
- **The editor can't spot every mistake** in a design. Playtest your caves.
