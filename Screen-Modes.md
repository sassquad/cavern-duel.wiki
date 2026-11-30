Cavern Duel's graphics are drawn for mode 12: 640 by 256 pixels in 16 colours. Since version 1.42 the game doesn't change to mode 12. It shows its picture in the middle of the screen, in whatever mode your desktop uses, with black around it, and leaves the desktop's colours alone.

## Sharp pixels

To keep the picture sharp, every pixel of the game is drawn the same size, so it's made as big as fits in whole multiples of its pixels. For example:

| Desktop | Game shown at |
| --- | --- |
| 800 × 600 | 640 × 512 |
| 1920 × 1080 | 1280 × 1024 (each pixel 2 × 4) |

## Filling the screen

To make the game as big as fits instead, type this at the command line (F12) before starting the game:

```
*Set CavernDuel$Screen Fill
```

Some pixels are then drawn bigger than others.

## Playing in mode 12

To play in mode 12 itself, as versions before 1.42 did, type:

```
*Set CavernDuel$Screen MODE12
```

Add the line to your boot sequence to make it permanent. The game also uses mode 12 by itself on RISC OS before 3.5, and on a machine too slow to show the game in a desktop mode.

In mode 12, a Risc PC may show the game letterboxed. This monitor definition for mode 12, from the !Xtreme megademo by BASS/Armaxess, fills the screen. Add it to the end of your monitor's file in `!Boot.Resources.Configure.Monitors`, then restart the machine:

```
# 640 x 256 mode (100Hz)
startmode
mode_name:
x_res:640
y_res:256
pixel_rate:26400
h_timings:120,40,0,640,50,0
v_timings:8,28,0,256,0,20
sync_pol:0
endmode
```

To go back to the usual behaviour, type `*Unset CavernDuel$Screen`.
