## Downloading

Each [release](https://github.com/sassquad/cavern-duel/releases/latest) has three files. You only need one of them.

| File | Use it for |
| --- | --- |
| `CavernDuel.zip` | A RISC OS machine, real or emulated |
| `CavernDuel.adf` | An emulator such as RPCEmu or Arculator, or writing to an 800K floppy disc |
| `CavernDuel-adf.zip` | The same disc image, zipped, if your browser or site only takes zip files |

## Installing from the zip

1. Copy `CavernDuel.zip` to your RISC OS machine.
2. Unpack it with SparkFS or InfoZip.
3. Copy `!CavenDuel` (the game) and `!CavernEd` (the cave editor) to your hard disc.

Unpack the zip on RISC OS, not on a Mac or PC. Unpacking it elsewhere loses the RISC OS file types, and the game won't run.

## Using the disc image

In RPCEmu, load `CavernDuel.adf` into floppy drive 0 from the **Disc** menu. Click the floppy disc icon on the icon bar to open it. You can play from the disc, but copy the apps to your hard disc if you want to save caves you make. The disc image keeps the file types, whichever computer you copy it to.

## Starting a game

1. Double-click `!CavenDuel`. Its icon appears on the icon bar.
2. Click the icon (or choose **Play** from its menu). The main menu appears.
3. Change the settings if you like, then click **Play** or press Space.

Middle-click the icon for its menu, with **Info**, **Instructions** and **Quit**. **Instructions** opens the full help in your web browser.

To leave, click **Desktop** on the main menu. The game stays on the icon bar, with your cave still loaded.

## Requirements

Cavern Duel is written in BBC BASIC. It has been tested in RPCEmu on RISC OS 3.71, 5.27 and 5.30, but not yet on real hardware. It is 32-bit safe, so it should run on a Raspberry Pi with RISC OS 5. On machines before the Risc PC it will run slowly. [[Network Play]] needs the Internet module, which is part of RISC OS's TCP/IP.
