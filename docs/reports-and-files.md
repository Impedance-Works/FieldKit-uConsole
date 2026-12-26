# Reports and files

Each saved scan is a folder of plain files. You do not need Fieldkit to open them.

| File | What it holds |
|---|---|
| `report.html` | The report: result, plot, peak table and settings. It is one file and works offline. |
| `trace.csv` | Every point of the sweep. |
| `peaks.csv` | The peaks, with level, limit and margin. |
| `meta.json` | How the scan was made. |

There is a [full example](../examples/README.md) you can open.

## The report

<img src="../images/report.webp" alt="A report for a simulated board, over the limit at 48 MHz" width="640">

Open it in any browser, or print it. It shows the detector, distance, antenna and cable corrections, so someone else can see how you got the result.

## Check before you share

`report.html` and `meta.json` can hold more than the measurement:

- **where the scan was made**, if the uConsole had a GPS fix
- **the name of the uConsole** on your network
- **the product name** you typed in

Look at them before you post a report or send it to someone.

## trace.csv

| Column | Meaning |
|---|---|
| `freq_hz` | Frequency in hertz |
| `live` | Level in the last sweep |
| `maxhold` | Highest level seen |
| `average` | Average level |
| `minhold` | Lowest level seen |
| `correction_db` | Correction for the radio, antenna and cable, already added to the levels |
| `limit` | The limit at this frequency |
| `detector` | The level that was compared with the limit |

## peaks.csv

| Column | Meaning |
|---|---|
| `freq_hz` | Frequency in hertz |
| `level` | Measured level |
| `limit` | The limit at this frequency |
| `delta` | Level minus limit, in dB. Above zero is over the limit. |

## Projects

A project keeps the runs for one product together. It also holds the clocks on the board, so the harmonic finder knows them each time.

From a project you can:

- compare two runs, before and after a fix
- make one report that covers all its runs
- copy that report to a folder or a git repository, and show a QR code for it

A QR code or a public repository makes the report easy for others to open, so check it first.
