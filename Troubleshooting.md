# Troubleshooting

First look at the log: `~/.config/ft891ctl/ft891ctl.log` (Linux) or
`%APPDATA%\ft891ctl\ft891ctl.log` (Windows). For CAT problems start with `--trace`, which logs
every command and reply. Send the log with a bug report.

## The radio is not found

- Is the radio on and the USB cable plugged in?
- **Linux**: is your user in the `dialout` group? (`groups` should list it; log out and in
  after adding.) Check `ls /dev/serial/by-id/` for two CP2105 entries.
- **Windows**: is the CP210x driver installed? Device Manager should show two CP2105 COM ports.
- Is another program holding the port (rigctld, flrig, WSJT-X with a direct serial
  connection)? Close it.
- Give the port by hand: `--cat-port /dev/ttyUSB0` or `--cat-port COM5`.

## Connected, but replies time out

Set menu **05-07 CAT TOT** to at least 100 ms (1000 ms recommended).

## No transmit audio from the computer or phone

Almost always the radio still uses the front microphone. Set menu 11-05 (SSB) or 08-09 (DATA)
to **REAR**, or press **Switch to rear input** in the interface. See
[Radio Setup](Radio-Setup#audio-from-the-computer-rear-input).

## The phone cannot open the page

- Use the address printed at start, with the right port.
- Phone and computer must be on the same network (or both on the VPN).
- Linux firewall (`ufw`): `sudo ufw allow 8891:8892/tcp`.
- Windows Firewall: allow the program on private networks.

## The phone cannot open the HTTPS (microphone) address

The certificate is self-signed: accept the browser warning once. If the browser refuses, use
`tailscale serve` instead (see [Phone and Remote Use](Phone-and-Remote-Use)). On Windows there
is no HTTPS yet.

## No waterfall or audio

- Choose the sound card on the Settings tab.
- **Linux**: "busy" means another program uses the card; choose the **dsnoop** device. If
  `arecord` is missing: `sudo apt install alsa-utils`.

## PTT drops during long transmissions

Switch the PTT method to **RTS** on the Settings tab and set the radio's PTT SELECT menu to
match. See [Radio Setup](Radio-Setup#ptt-method).

## WSJT-X says the rig is not responding

Use *Hamlib NET rigctl* with `127.0.0.1:4532`, not the FT-891 entry, and make sure no separate
rigctld is running. See [Using with Other Programs](Using-with-Other-Programs).

## Power on does not work

Power on works only if the radio's USB port stays visible while the radio is off. Power off
always works. Try it at home before relying on it remotely.