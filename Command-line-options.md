# Command Line Options

```text
--cat-port PATH   CAT port, e.g. /dev/ttyUSB0 or COM5 (default: automatic search)
--ptt-port PATH   RTS/DTR PTT port (default: the CAT port's pair)
--web-port N      web interface port (default: 8891)
--web-bind ADDR   web interface address (default: 0.0.0.0); 127.0.0.1 = this computer only
--tls-port N      HTTPS port (default: web port + 1, 0 = off)
--rig-port N      rigctld-compatible port (default: 4532, 0 = off)
--rig-bind ADDR   rigctld-compatible address (default: 127.0.0.1)
--poll-ms N       polling interval with an open interface (default: 250)
--arecord PATH    arecord program (Linux)
--aplay PATH      aplay program (Linux)
--no-ai           do not use the radio's Auto Information
--trace           log every CAT command
--config-dir PATH settings folder
--lang hu|en      interface language (default: system language)
--new-pin         make a new PIN
```

## Examples

Fixed port and English interface:

```bash
./ft891ctl --cat-port /dev/ttyUSB0 --lang en
```

Let other computers on the network use the rigctld port (e.g. WSJT-X on a second PC):

```bash
./ft891ctl --rig-bind 0.0.0.0
```

> The rigctld port has no PIN. Open it to the network only if you trust every device on it.

Two copies on one computer (e.g. Linux and Wine for testing, not at the same time on the same
radio):

```bash
./ft891ctl --web-port 8893 --rig-port 4533 --config-dir ~/ft891-test
```

## Start automatically (Linux)

A systemd user service starts the program at login. Create
`~/.config/systemd/user/ft891ctl.service`:

```ini
[Unit]
Description=FT891 Next

[Service]
ExecStart=%h/FT891-Next/ft891ctl
Restart=on-failure

[Install]
WantedBy=default.target
```

Then:

```bash
systemctl --user daemon-reload
systemctl --user enable --now ft891ctl
journalctl --user -u ft891ctl -f      # see the output, including the PIN
```