# Radio Setup

## CAT menu settings

| Menu | Value | Why |
|---|---|---|
| 05-06 CAT RATE | 38400 | Any speed is detected; this one is the fastest |
| 05-07 CAT TOT | 1000 ms | The default 10 ms can break CAT replies |
| 05-08 CAT RTS | DISABLE | Both work when the port is recognised |

The **Settings** tab shows these three values and warns when one is not right. The program
only reads them: change them on the radio itself.

## PTT method

On the **Settings** tab choose how the program keys the radio:

- **CAT** - the `TX` command over the CAT port. Simplest, no extra setting.
- **RTS** or **DTR** - a line on the second (Standard) USB port. Use this if CAT PTT drops
  during long transmissions.

With RTS or DTR, the radio's own PTT setting for the mode must be the same: menu
**08-10 DATA PTT SELECT** for DATA modes, **11-08 SSB PTT SELECT** for SSB. The Settings tab
warns when they do not match. With CAT these menus do not matter.

Use **Test: 1 s transmit** to check, with a dummy load connected.

## Audio from the computer (rear input)

For digital modes and for the remote microphone the radio must take audio from the rear USB
port:

- SSB: menu **11-05 SSB MIC SELECT** = REAR
- DATA: menu **08-09 DATA IN SELECT** = REAR

When the Mic button is on and the radio uses its front microphone, the interface shows a
warning with a **Switch to rear input** button. The same place offers **Back to hand
microphone** later.

Set the level with menu **16-11 SSB DATA GAIN** (SSB) or **16-14 DATA DATA GAIN** (DATA) and the
microphone slider, on a dummy load, watching ALC.

## Menu 11-07

The program changes USB/LSB through the SSB BFO menus. Menu 11-07 is written only when the
radio's menu table matches the 2017 CAT reference. On older firmware this menu number was SSB
PTT SELECT, so the program checks first and leaves it alone if the table is different.