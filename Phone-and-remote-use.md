# Phone and Remote Use

## On your home network

Open the **From a phone** address printed at start (e.g. `http://192.168.1.20:8891`) on the
phone and enter the **PIN**. The phone remembers it for 30 days while the program runs. No PIN
is needed on the computer itself.

To get a new PIN, start the program once with `--new-pin`.

## Phone microphone (HTTPS)

Browsers give access to the microphone only over HTTPS. The Linux build starts an HTTPS server
on the web port + 1 (`https://192.168.1.20:8892`) with its own certificate. The browser warns
once; accept the warning. On Android Chrome this is usually enough.

Then press **Mic** on the phone and hold **Transmit**. Check the
[rear input](Radio-Setup#audio-from-the-computer-rear-input) first.

The Windows build has no HTTPS yet; use `tailscale serve` (below).

## From outside your home

Use a **VPN** such as WireGuard or Tailscale.

> **Do not forward the port on your router.** The interface can key the transmitter, and a
> PIN is not enough protection on the open internet.

### Tailscale

With Tailscale installed on the computer and the phone, the program's addresses also include
the Tailscale address (100.x.x.x). For the microphone, a real certificate is simpler than the
self-signed one:

```bash
sudo tailscale serve --bg 8891
```

Then open the `https://<computer>.<tailnet>.ts.net` address on the phone. This works on Linux
and Windows.

## Only on this computer

To refuse all network connections:

```bash
./ft891ctl --web-bind 127.0.0.1
```