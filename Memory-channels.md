# Memory Channels

The **Memory** tab shows channels 001-099 and the band-edge pairs P1L-P9U in a table.
**Read all** reads them from the radio.

- Edit frequency, mode, name and shift in the table. Rows not yet in the radio are highlighted;
  **Write to radio** sends them.
- **Recall** tunes the radio to the channel.
- **Show empty** also lists empty channels, so you can fill one.

Channels cannot be deleted over CAT, only overwritten. The CTCSS tone value is not part of the
memory command.

## CSV export and import

**Download CSV** saves all channels; **Load CSV** reads a file into the table (then use
**Write to radio**). The first line names the columns, in any order:

```text
channel,freq_hz,mode,name,shift,clar_on,clar_hz,tone
```

The Hungarian header (`csatorna,frekvencia_hz,mod,nev,eltolas,clar_be,clar_hz,hang`) is read
too.

| Column | Values |
|---|---|
| channel | 1-99, or P1L ... P9U |
| freq_hz | frequency in Hz, e.g. `145500000` |
| mode | LSB, USB, CW, CW-R, FM, FM-N, AM, AM-N, RTTY-L, RTTY-U, DATA-L, DATA-U |
| name | up to 12 ASCII characters |
| shift | 0 simplex, 1 plus, 2 minus |
| clar_on, clar_hz | clarifier on (1/0) and offset |

A spreadsheet program can edit the file; save it as CSV with commas.