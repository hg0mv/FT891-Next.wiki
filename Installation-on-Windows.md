# Installation on Windows

> The Windows build is a **beta** (0.7-beta1). Please report what works and what does not.

## 1. Install the radio driver

The FT-891 uses a Silicon Labs CP2105 USB chip. Install the **CP210x USB to UART Bridge VCP
driver** from the Silicon Labs or Yaesu website. After installing, Device Manager shows two
ports under *Ports (COM & LPT)*:

- *Silicon Labs Dual CP2105 USB to UART Bridge: **Enhanced** COM Port* - CAT
- *Silicon Labs Dual CP2105 USB to UART Bridge: **Standard** COM Port* - PTT (RTS/DTR)

## 2. Get the program

Download `ft891ctl-win64-v0.7-beta.zip` from the
[Releases](https://github.com/hg0mv/FT891-Next/releases) page and unpack it to a folder, for
example `C:\FT891Next`.

## 3. Start

Open a command window (**Win+R**, type `cmd`, Enter), then:

```bat
cd C:\FT891Next
ft891ctl.exe
```

The program finds the Enhanced COM port by itself. If it does not, give the port by hand:

```bat
ft891ctl.exe --cat-port COM5
```

Open `http://127.0.0.1:8891` in a browser.

The first time, Windows Firewall asks whether the program may accept connections. Allow it
on **private networks** if you want to use a phone; otherwise you can deny it.

## What is different on Windows

| | Linux | Windows |
|---|---|---|
| Rig control, menus, memories, rigctld port | yes | yes |
| Waterfall, receive audio, SSTV | yes | yes |
| Microphone from the browser on the same computer | yes | yes |
| Microphone from a phone (needs HTTPS) | yes | only through `tailscale serve` |
| Sound devices | ALSA names | Windows device names |

## Files

| What | Where |
|---|---|
| Settings | `%APPDATA%\ft891ctl\config` |
| Log | `%APPDATA%\ft891ctl\ft891ctl.log` |
| Menu backups | `%APPDATA%\ft891ctl\backups` |
| SSTV pictures | `%APPDATA%\ft891ctl\sstv` |

Type `%APPDATA%\ft891ctl` into the Explorer address bar to open the folder.

## Building the exe yourself

The Windows build is made on Linux with MinGW:

```bash
sudo apt install mingw-w64
make windows
```

## Running under Wine

The Windows build also runs under Wine on Linux, which is useful for testing. Map the radio's
two ports to COM numbers once:

```bash
CAT=$(ls /dev/serial/by-id/*CP2105*-if00*)
PTT=$(ls /dev/serial/by-id/*CP2105*-if01*)
wine reg add 'HKLM\Software\Wine\Ports' /v COM10 /d "$CAT" /f
wine reg add 'HKLM\Software\Wine\Ports' /v COM11 /d "$PTT" /f
wineserver -k
```

Stop the Linux version first (both cannot open the port), then:

```bash
WINEDEBUG=-all wine ft891ctl.exe --cat-port COM10 --web-port 8893 --rig-port 4533
```