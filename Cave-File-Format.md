A cave file is plain text, file type &022 (`CaveFile`), written by the [[Cave Editor]] and read by the game. This page is for the curious, and for anyone writing tools of their own. It describes the format as the editor and game read and write it.

## Layout

1. **One character:** `*` for an ordinary cave, or `#` for a [protected](Saving-and-Sharing-Caves#protected-caves) one.
2. **32 screens,** one after another. They go up each column of the map in turn: screen (0,0), (0,1), (0,2), (0,3), then (1,0) and so on, to (7,3). Screen (0,0) is the bottom-left of the map.
3. **Each screen** is one character per square, row by row from the top row (row 15) down to the bottom row (row 0), and left to right along each row (column 0 to 15). A `-` follows the 256 squares.
4. **A staircase** (`7`) is followed straight away by four more characters: where it leads, as screen across, screen up, square across and square up. Each is a letter, `A` for 0, `B` for 1, and so on (so up to `P` for 15).

There's nothing after the last screen's `-`. A cave with no staircases is 8,225 bytes long (1 + 32 × 257), and each staircase adds 4.

## The squares

| Character | Square | Character | Square |
| :---: | --- | :---: | --- |
| `0` | Grey path | `A` | Fish |
| `5` | Grey paved path | `B` | Apple |
| `8` | Brown tile path | `C` | Shield |
| `9` | Purple path | `D` | Red potion |
| `G` | Disguised path | `E` | Sandwich |
| `H` | Null path (dead space) | `F` | Green potion |
| `1` to `4` | Walls | `6` | Magic teleport |
| `P` | Player 1's start | `7` | Staircase, then four letters |
| `Q` | Player 2's start | | |

[[Editor Icons]] shows what each one looks like and does.

## An example

A staircase saved as `7AALE` is a staircase leading to screen (0,0), square 11 across and 4 up: `A` is 0, `L` is 11, and `E` is 4.

## Checking

The editor checks for the `-` after each screen as it loads a cave, and says the file is damaged if one is missing.

In a [[network game|Network Play]], the game checks the cave the host sends more thoroughly before using it. It refuses the cave unless:

- every square is one of the characters above;
- every staircase's four letters lead somewhere inside the cave;
- every screen ends with `-`, and nothing follows the last one;
- there are no more than 20 staircases and no more than 200 items (`A` to `F`);
- there's exactly one `P` and one `Q`.
