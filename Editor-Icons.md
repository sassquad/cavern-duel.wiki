These are the icons in the editor's Game Icons window, in order: left to right, then down, in each group. "In the file" is the character each icon is saved as, described in [[Cave File Format]].

![The Game Icons window](images/game-icons.png)

## Path icons

Paths are the squares players walk on.

| | Icon | In the game | In the file |
| :---: | --- | --- | :---: |
| ![](images/icons/path-grey.png) | **Grey path** | A plain path. The game scatters food, shields, potions and weapons on these squares only, and players can only start on them | `0` |
| ![](images/icons/path-paved.png) | **Grey paved** | A path. Random teleports can land here, but nothing is scattered on it | `5` |
| ![](images/icons/path-brown.png) | **Brown tile** | A prettier path. Nothing is scattered on it | `8` |
| ![](images/icons/path-purple.png) | **Purple path** | A path that stays bare: nothing is scattered on it | `9` |
| ![](images/icons/path-disguised.png) | **Disguised path** | Looks like a wall, but can be walked through. Use it for secret passages | `G` |
| ![](images/icons/path-null.png) | **Null path** | A dead space: shown black in the game, it can't be walked on, but shots fly across it. Nothing is placed on it, and no teleport lands on it. Use it to fill the space around oddly shaped caves, as Complex and MontMyrder do | `H` |

## Item icons

The game scatters items of its own, as many as the main menu's settings ask for. The item icons let you place extra ones exactly where you want, for example to fill a bonus room. Weapons can't be placed in the editor: the game scatters those itself.

| | Icon | In the game | In the file |
| :---: | --- | --- | :---: |
| ![](images/icons/item-shield.png) | **Shield** | Extra shielding for battle | `C` |
| ![](images/icons/item-apple.png) | **Apple** | Energy | `B` |
| ![](images/icons/item-fish.png) | **Fish** | Energy | `A` |
| ![](images/icons/item-sandwich.png) | **Sandwich** | Energy | `E` |
| ![](images/icons/item-red-potion.png) | **Red potion** | Energy, by magic | `D` |
| ![](images/icons/item-green-potion.png) | **Green potion** | Teleports you to a random place in the cave | `F` |

## Wall icons

Four different-looking walls, which all act the same: players can't walk through them, and shots stop at them.

| | | | |
| :---: | :---: | :---: | :---: |
| ![](images/icons/wall-1.png) | ![](images/icons/wall-2.png) | ![](images/icons/wall-3.png) | ![](images/icons/wall-4.png) |
| `1` | `2` | `3` | `4` |

## Teleports

Shots stop at both kinds of teleport.

| | Icon | In the game | In the file |
| :---: | --- | --- | :---: |
| ![](images/icons/teleport-magic.png) | **Magic teleport** | Takes you to a random place in the cave, on a grey path or grey paved square | `6` |
| ![](images/icons/teleport-staircase.png) | **Staircase** | Takes you to a place you choose. See [[Staircase Teleports]] | `7` and four letters |

## Players

| | Icon | | In the file |
| :---: | --- | --- | :---: |
| ![](images/icons/player-2.png) | **Player 2** (top icon, red) | Where player 2 starts | `Q` |
| ![](images/icons/player-1.png) | **Player 1** (bottom icon, green) | Where player 1 starts | `P` |

There's only one of each: placing a player again moves it. A player can only be placed on a plain grey path square, and not on the other player; anywhere else, the editor beeps. Both players must be placed before a cave can be saved.

## The Icons Draw file

The game comes with a Draw file called **Icons**, next to `!CavenDuel` and `!CavernEd`. It shows the items, teleports, weapons and special squares, as they look in the game, with what each one does. Double-click it to open it in Draw.

![The Icons Draw file: Cavern Duel Game Icons, listing each item, teleport, weapon and special square with its sprite and purpose](images/icons-drawfile.png)

Its "Blue block" is the purple path in the editor, and its "Null space" is the null path.
