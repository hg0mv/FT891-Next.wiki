# Waterfall and Audio

All audio features use the radio's built-in USB sound card. Choose it on the **Settings** tab
under **Sound card**:

- **Linux**: pick the device named after the radio's codec (e.g. *USB Audio CODEC*). If another
  program (fldigi, WSJT-X, an SSTV program) uses the same card, choose the device starting
  with **dsnoop** so both can listen.
- **Windows**: pick the radio's input (e.g. *Microphone (USB Audio CODEC)*). The list shows
  *receive and transmit* next to devices that also have a matching output.

## Waterfall

The **Waterfall** button shows 0-3000 Hz of the receiver audio. Click on it to tune to that
point. Switch the click to **notch** to place the manual notch on an interfering carrier.

## Receive audio

The **Audio** button plays the receiver audio in the browser (8 kHz, telephone quality, which
is enough for SSB). The volume slider next to it sets the browser volume only.

## Microphone

The **Mic** button sends your computer's or phone's microphone to the radio, only while
**Transmit** is held. Requirements:

1. The radio must use the [rear input](Radio-Setup#audio-from-the-computer-rear-input).
2. The browser must allow the microphone, which needs HTTPS except on the computer itself (see
   [Phone and Remote Use](Phone-and-Remote-Use#phone-microphone-https)).

Set the level on a dummy load: microphone slider plus radio menu 16-11, watching ALC.

## Microphone EQ

The **Levels** tab has a three-band EQ editor for the radio's microphone equalizer, separately
for normal and processor mode. The curve is approximate; changes are sent with **Write to
radio**, or dropped with **Discard**. Listen to the real sound while transmitting.

## Filter panel

The **Receive** tab draws the passband with the filter width, IF shift, contour, notch and APF,
so you see what each control does.