Two players can each play on their own machine, with their own keyboard, on a home network or anywhere on the internet. Each machine shows the usual split screen.

## Before you start

- Both machines need **the same version** of Cavern Duel: 1.43 can only play 1.43.
- Both need the **Internet module**. If the game says it isn't loaded, turn on TCP/IP in Configure's Network settings and restart the machine.

## Starting a game

1. **The host** sets up the menu and chooses a cave, then clicks **Host**.
   - Press **H** to play on your home network. Your machine's address appears along the bottom of the menu.
   - Press **I** to play over the internet. A four-letter room code appears instead.
2. Tell the other player the address or room code.
3. **The other player** clicks **Join**, types the address or code, and presses Return.

The game starts on both machines with the host's settings and cave. A message says which player you are: the host is player 1 and the other player is player 2. On your own machine you can use either set of keys.

Join remembers what you typed until the machine restarts, and keeps trying every second if the host isn't ready yet. An address can be numbers or a machine's name. Four letters on their own are taken as a room code.

## During the game

- **Tab** cancels while you're connecting.
- During a game, Tab asks the player who pressed it whether to return to the menu. Both machines pause while they decide, and the other player sees who is deciding. If they answer yes, both machines return to the menu.
- **Pause** (Delete) is switched off in a network game.

## Over the internet

Both machines connect out to the Cavern Duel relay at `relay.sassquad.net`, which pairs them up by room code. There's nothing to set up on your router. A room closes if nobody joins it within 15 minutes.

To use a different relay, type `*Set CavernDuel$Server <address>` before starting the game.

## On a home network

The host's machine accepts the connection on TCP port **30123**, so any firewall on the host needs to allow it. If the host uses a different port, the other player adds it to the address as `:port`.

## In an emulator

Over the internet, the game works in RPCEmu as it is.

To host a home network game in RPCEmu:

- In the emulator's **Settings → NAT Port Forwarding Rules**, forward TCP port 30123 to port 30123.
- The other player types **your computer's** network address, such as `192.168.1.20`, not the address RISC OS has. The game says so instead of showing an address. On a Mac, your address is in **System Settings → Network**; on Windows, `ipconfig` shows it as the IPv4 Address.
- Allow RPCEmu through your computer's firewall when it asks.
- If RISC OS runs in a virtual machine (for example in Parallels), it needs bridged networking for other computers to reach it.

Only one emulator on a computer can have the port at a time. A second one can still join a game, or host one over the internet.

## How it works

The two machines run the same game in step. Each frame, each machine sends the other its player's keys, and the keys take effect a few frames later on both, so a slow connection doesn't slow the game. The [technical notes](https://github.com/sassquad/cavern-duel/blob/main/docs/network-play.md) explain more, and [relay-server.md](https://github.com/sassquad/cavern-duel/blob/main/docs/relay-server.md) explains how to run your own relay.
