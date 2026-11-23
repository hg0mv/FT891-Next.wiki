# Using with Other Programs

FT891 Next owns the radio's serial port, so other programs cannot open it directly. Instead
they connect to the built-in **rigctld-compatible port** at `127.0.0.1:4532`.

> Do not run a separate `rigctld`: it would try to open the same serial port.

## WSJT-X and JS8Call

Settings → Radio:

| Field | Value |
|---|---|
| Rig | Hamlib NET rigctl |
| Network Server | `127.0.0.1:4532` |
| PTT Method | CAT |
| Mode | Data/Pkt (or None) |
| Split Operation | Rig or Fake It |

Choose the radio's USB audio device in Settings → Audio, as usual.

## fldigi

Configure → Rig Control → Hamlib: rig **Hamlib NET rigctl**, device `127.0.0.1:4532`, and
tick *Use Hamlib*. PTT: *Use Hamlib PTT*.

## Mode lock

When **Mode lock** is on (Settings tab), other programs cannot change the mode. You can still
change it in the interface. Useful when a program keeps switching e.g. USB to DATA-U.

## Loggers

Loggers can use the rigctld commands `f` (frequency) and `m` (mode), or a simple HTTP request:

```text
GET http://127.0.0.1:8891/api/rig
```

```json
{"connected":1,"freq":14074000,"freq_b":7074000,"mode":"PKTUSB","adif_mode":"DATA","tx":0,"split":0}
```

`adif_mode` is the mode name to write in an ADIF log.

## Ports

| Port | Use | Change with |
|---|---|---|
| 8891 | web interface | `--web-port` |
| 8892 | HTTPS (Linux) | `--tls-port` |
| 4532 | rigctld-compatible | `--rig-port`, `--rig-bind` |