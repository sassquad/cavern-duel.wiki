A staircase takes a player to a place you choose: another part of the same screen, or anywhere else in the cave. Use them to reach areas there's no other way into, such as bonus rooms. A cave can have up to 20.

![A staircase being set up: the purple four-pointed marker shows its destination, and the Teleport attributes window gives it as Map 0, 0 and Screen 11, 4](images/editor/staircase.png)

## Placing a staircase

1. Click the **staircase** icon in the Game Icons window, so it's the draw icon.
2. Click a square in the editor window. The staircase appears there.
3. With the staircase still the draw icon, click the staircase again. (Double-clicking an empty square does steps 2 and 3 at once.)

The Game Icons window is replaced by the **Teleport attributes** window. A purple four-pointed marker in the editor window shows where the staircase leads. At first, that's the staircase's own square.

If you click a staircase with another icon selected, you draw over it, and its destination is lost.

## Choosing where it leads

The Teleport attributes window shows the destination in two parts:

- **Map:** which screen, across (0 to 7) and up (0 to 3), as in the editor window's title.
- **Screen:** which square on that screen, across (0 to 15) and up (0 to 15), counting from the bottom-left corner.

To change it:

- **Click a square in the editor window** to move the marker there.
- **Click a screen in the Map window** to choose another screen. The marker stays at the same square.
- **Use the arrows** either side of each number to step it up or down. You can also type a number and press Return. The up and down arrow keys move between the four boxes.

Then:

- **OK** keeps the destination.
- **Cancel** puts it back to the staircase's own square.

Either way, the Game Icons window comes back.

To change a staircase's destination later, select the staircase icon and click the staircase again.

## Check the destination

The editor doesn't check what's at the destination, so make sure it's a square a player can stand on, such as a path. Avoid sending players into walls, onto another teleport, or back onto the staircase itself, and playtest each one.

## Removing a staircase

Draw over it with any other icon, or with the erase icon (Adjust).
