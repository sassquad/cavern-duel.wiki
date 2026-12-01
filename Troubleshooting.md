## The game won't run after unzipping

The zip was probably unpacked on a Mac or PC, which loses the RISC OS file types. Copy `CavernDuel.zip` itself to RISC OS and unpack it there with SparkFS or InfoZip, or use the `CavernDuel.adf` disc image, which keeps its file types. See [[Getting Started]].

## The game returns to the desktop when a player walks off the edge of a cave

This happens in versions before 1.43, in caves without a wall all round their edge. Update to the [latest release](https://github.com/sassquad/cavern-duel/releases/latest), or add a wall around the cave in the [[Cave Editor]].

## "The Internet module isn't loaded"

[[Network Play]] needs TCP/IP. Turn it on in Configure's Network settings and restart the machine.

## The other player can't join my home network game

- Check you're both running the same version.
- Check they typed the address shown on your screen.
- A firewall on your machine must allow TCP port 30123.
- In RPCEmu, see [In an emulator](Network-Play#in-an-emulator): the port needs forwarding, and the other player types your computer's address.
- If you can't get it working, play over the internet instead (press I after clicking Host). It needs no setup.

## The room code doesn't work

Rooms close if nobody joins within 15 minutes, so the host may need to click Host again for a new code. Check both machines are running the same version.

## I can't save caves in the editor

- The cave may be protected: some of the included caves are. Start from CaveFile instead.
- You can't save into a read-only archive or a CD-ROM. Copy `!CavernEd` and `!CavenDuel` to your hard disc first.

## Another program uses the same file type as cave files

Cave files are file type &022. The help in both `!CavenDuel` and `!CavernEd` explains how to change it to a type of your choice, which means editing their sprites, `!Boot`, `!Run` and BASIC files.

## My keys weren't kept

If the Keys screen said the keys couldn't be saved, the game couldn't write to your Choices folder, or to `!CavenDuel` on a system without one. On a system without Choices, that happens when `!CavenDuel` is on a locked or read-only disc, such as a write-protected floppy. Copy `!CavenDuel` to your hard disc and choose the keys again. See [Choosing your own keys](How-to-Play#choosing-your-own-keys).

## The game is letterboxed, too small or too big

See [[Screen Modes]].

## Something else

[Open an issue](https://github.com/sassquad/cavern-duel/issues) on GitHub, saying which version of the game and of RISC OS you're using, and what happened.
