# SSTV Decoder

The **SSTV** tab receives slow-scan TV pictures.

1. Choose the [sound card](Waterfall-and-Audio).
2. Tune to an SSTV frequency, e.g. **14.230 MHz USB**.
3. Press **Listen**.

When a picture starts (VIS header), it appears line by line on every open interface, with the
mode and line counter. Finished pictures are saved as PNG and shown under **Saved pictures**.

If the start of a picture was missed, choose the mode by hand and press **Start**.

## Supported modes

Scottie 1, Scottie 2, Scottie DX, Martin 1, Martin 2, Robot 36, Robot 72, PD 50, PD 90, PD 120,
PD 160, PD 180, PD 240, PD 290.

## Notes

- Reception stops while transmitting.
- Slant from a slightly wrong sample rate is corrected automatically.
- Pictures are kept in `~/.config/ft891ctl/sstv` (Linux) or `%APPDATA%\ft891ctl\sstv`
  (Windows); the last 50 are kept.
- The decoder is tested with generated signals; on-air reports are welcome.