# Installation on Linux

These steps are for Debian, Ubuntu and similar systems.

## 1. Install the tools

```bash
sudo apt install build-essential git alsa-utils libssl-dev openssl
```

- `alsa-utils` gives `arecord` and `aplay`, used for the waterfall and audio.
- `libssl-dev` is needed for HTTPS. Without it the program still builds, but a phone
  microphone will not work (browsers allow the microphone only over HTTPS).

## 2. Get the program

Either clone the repository:

```bash
git clone https://github.com/hg0mv/FT891-Next.git
cd FT891-Next
```

or download the source from the [Releases](https://github.com/hg0mv/FT891-Next/releases) page
and unpack it.

## 3. Build

```bash
make
```

## 4. Serial port access

Your user must be in the `dialout` group to open the radio's USB port. Do this once, then log
out and back in:

```bash
sudo usermod -a -G dialout $USER
```

## 5. Start

Connect the radio with a USB cable, switch it on, then:

```bash
./ft891ctl
```

The program finds the radio's port and speed by itself and prints its addresses:

```text
FT891 Next 0.7-beta1
  This computer:  http://127.0.0.1:8891
  From a phone:   http://192.168.1.20:8891
  With mic:       https://192.168.1.20:8892
  PIN:            123456
```

Open the first address in a browser. Stop the program with **Ctrl+C**.

## Updating

```bash
cd FT891-Next
git pull
make
```

## Files

| What | Where |
|---|---|
| Settings | `~/.config/ft891ctl/config` |
| Log | `~/.config/ft891ctl/ft891ctl.log` |
| Menu backups | `~/.config/ft891ctl/backups` |
| SSTV pictures | `~/.config/ft891ctl/sstv` |

## Testing without a radio

A simulator is included:

```bash
python3 tools/ft891sim.py --link /tmp/ft891 &
./ft891ctl --cat-port /tmp/ft891
```

`make test` runs the automatic tests (about 3 minutes; the SSTV tests need `python3-numpy`).