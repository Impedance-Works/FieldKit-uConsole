<p align="center">
  <img src="images/banner.png" alt="Fieldkit running a scan on a uConsole" width="100%">
</p>

<h1 align="center">Fieldkit</h1>

<p align="center">
  <b>EMC pre-compliance software for the uConsole.</b><br>
  Scan your board at your own bench, and fix the likely problems before you pay for lab time.
</p>

<p align="center">
  <a href="https://impedance.works/fieldkit/?from=github">Website</a> ·
  <a href="CONTRIBUTING.md">Help out</a>
</p>

> [!NOTE]
> **Coming soon.** There is nothing to download here yet.
> Watch this repository to hear about the first release: **Watch > Custom > Releases**.

## What it does

| Plan the tests | Scan the board |
|:---:|:---:|
| <img src="images/fk-plan.webp" alt="The standards planner" width="420"> | <img src="images/fk-scan.webp" alt="A scan with one peak over the limit" width="420"> |
| Lists the emissions and immunity standards that are likely to apply. | Sweeps from 30 MHz to 1 GHz against the limit line. |
| **Read the result** | **Find the cause** |
| <img src="images/fk-res.webp" alt="A table of peaks with their margins" width="420"> | <img src="images/fk-harm2.webp" alt="Peaks matched to a 12 MHz USB crystal" width="420"> |
| Lists every peak with its margin, worst first. | Shows which clock harmonics could cause each peak. |

It also has a near-field probe mode, saved reports and an EMC calculator.

These are real Fieldkit screens, with simulated data.

## Pre-compliance, not a certificate

- You still need an accredited lab. A clean scan does not promise a pass.
- Without a calibration, levels are marked uncalibrated and get no pass or fail.
- The quasi-peak reading is an estimate from max hold and average. It is not a CISPR 16 detector.

## What it runs on

- **A uConsole**, a pocket Linux computer by ClockworkPi.
- **An AIO V2 radio board**, which fits inside and adds an RTL-SDR receiver.
- **An antenna**, to scan the whole product, or **a near-field probe**, to move over the board.

Fieldkit is our software. The hardware is made by other people.

## Credits

uConsole photo by [Masahiko OHKUBO](https://commons.wikimedia.org/w/index.php?curid=170291609), [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/). We put a Fieldkit screen in it. ClockworkPi makes the uConsole and does not endorse Fieldkit.

Made by [Impedance Works](https://impedance.works/?from=github).
