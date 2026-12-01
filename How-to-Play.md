Your aim is to find your opponent and defeat them before they defeat you. First, explore the caves for food, weapons and armour, so you're ready when you meet.

## The main menu

![The main menu, with settings for food, teleports, weapons and shields](https://raw.githubusercontent.com/sassquad/cavern-duel/main/docs/images/menu.png)

The four boxes set how much food, how many teleports, weapons and shields are scattered through the caves. Click a box with Select to increase it and with Adjust to decrease it. The starting values suit an average game.

The **Keys** button, below the boxes, opens the [Keys screen](#choosing-your-own-keys). The buttons along the bottom:

| Button | What it does |
| --- | --- |
| Instructions | Opens the full help |
| Play | Starts a game (or press Space) |
| Host | Starts a [network game](Network-Play) for someone else to join |
| Join | Joins someone else's network game |
| Desktop | Returns to the desktop |
| Load cave | Chooses a different cave from the game's Screens folder |

## The screen

The screen is split in two: player 1 at the top, player 2 below. Each half shows an overhead view of the part of the cave that player is in.

To the right of each half is a status panel:

- **Weapon**, at the top: the weapon you're carrying.
- **Energy**, the left bar. Lose it all and you lose the game.
- **Shields**, the right bar: how much protection you have against injury.
- **Magic map**, in the middle: shows roughly where your opponent is.

## Controls

These are the standard keys:

| Player 1 (top) | Action | Player 2 (bottom) |
| :---: | :---: | :---: |
| Z | Left | B or Keypad 1 |
| X | Right | N or Keypad 2 |
| F | Up | K or Keypad 6 |
| C | Down | M or Keypad 3 |
| G | Fire | L or Keypad + |

| Key | During a game |
| :---: | --- |
| Q | Quiet: sound off, and on again |
| Delete | Pause |
| Copy | Carry on after a pause |
| Tab | Return to the main menu |

Tab asks first, because the game can't be gone back to: press Y to leave or N to carry on. Clicking **Play** again starts a new game.

![The question Tab asks: Return to the menu? Y - Yes, N - No](https://raw.githubusercontent.com/sassquad/cavern-duel/main/docs/images/tab-question.png)

## Choosing your own keys

![The Keys screen, with each player's keys and the Change keys, Standard keys and Back to menu buttons](https://raw.githubusercontent.com/sassquad/cavern-duel/main/docs/images/keys.png)

Click **Keys** on the main menu. The Keys screen shows both players' keys, with three buttons:

- **Change keys:** player 1, then player 2, presses a key for left, right, up, down and fire in turn. A box shows whose turn it is. Press Tab to cancel and keep the keys you had.
- **Standard keys:** puts back the keys in the table above.
- **Back to menu.**

Q, Tab, Delete, Copy, Escape and F12 do other jobs, so they can't be chosen, and no key can be used twice. Shift, Ctrl and Alt can be chosen, and the left and right ones count as different keys. S is free, so WASD works.

Your keys are kept for next time, in RISC OS's Choices folder (`CavernDuel.Keys`), or inside `!CavenDuel` on a system without one. If they can't be saved, for example on a read-only disc, they last until you leave the game, and the screen says so. In a [network game](Network-Play), each player uses the keys chosen on their own machine.

## What you'll find

**Weapons.** Picking up a weapon drops the one you had in its place. Weapons can be thrown, fired or brandished, and some are much better than others. Finding out which is best is part of the game, but the game's own Icons file gives this much away:

| | Weapon | |
| :---: | --- | --- |
| ![](images/icons/weapon-sword.png) | Sword | Hand-to-hand combat |
| ![](images/icons/weapon-trident.png) | Trident | Hand-to-hand combat |
| ![](images/icons/weapon-stone.png) | Stone | Thrown a short distance |
| ![](images/icons/weapon-axe.png) | Axe | Thrown a moderate distance |
| ![](images/icons/weapon-bow.png) | Bow and arrows | Fired a very long distance |

**Food.** Apples, fish and sandwiches give you some energy.

**Shields.** Extra protection for battle. You can carry up to five. Fighting without any isn't recommended.

**Potions.** Red potions give you a lot of energy. Green potions teleport you somewhere random in the caves.

**Teleports.** Magic teleports take you somewhere random, like a green potion. Staircases take you to a fixed place, often an area you can't otherwise reach.

**Dead spaces.** The black squares can't be walked across, but you can fire across them.

## Hints and tips

- Collect as much armour as you can.
- Find out which weapons are the most effective.
- Some weapons can fire further than one screen.
- Use food sparingly, however much there is.
- You can't fire through a teleport.
- Not all the walls are solid.
- A teleport won't always take you away from your opponent.
- In a battle, keep walking back and forth while firing.
- No food or weapons are placed on purple squares.
- Look out for the bonus rooms.

## Other caves

The game comes with five caves: **Default**, **Complex**, **MontMyrder**, **Stonehenge** and **CaveFile**. Default is loaded when the game starts. To play another, click **Load cave** on the main menu, or drag a cave file to the game's icon on the icon bar. CaveFile is a nearly empty starting point for the [[Cave Editor]].
