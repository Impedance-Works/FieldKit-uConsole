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
  <a href="docs/README.md">Guides</a> ·
  <a href="examples/README.md">Example report</a> ·
  <a href="CONTRIBUTING.md">Help out</a>
</p>

> [!NOTE]
> **Coming soon.** There is nothing to download here yet, but you can read the guides and see an example report.
> Watch this repository to hear about the first release: **Watch > Custom > Releases**.

## What it does

| Plan the tests | Scan the board |
|:---:|:---:|
| <img src="images/fk-plan.webp" alt="The standards planner" width="420"> | <img src="images/fk-scan.webp" alt="A scan with one peak over the limit" width="420"> |
| Lists the emissions and immunity standards that are likely to apply. | Sweeps from 30 MHz to 1 GHz against the limit line. |
| **Read the result** | **Find the cause** |
| <img src="images/fk-res.webp" alt="A table of peaks with their margins" width="420"> | <img src="images/fk-harm2.webp" alt="Peaks matched to a 12 MHz USB crystal" width="420"> |
| Lists every peak with its margin, worst first. | Shows which clock harmonics could cause each peak. |

These are real Fieldkit screens, with simulated data.

## From a peak to a fix

A scan tells you there is a problem. These tools help you find it.

| Question | Tool |
|---|---|
| Is it my product, or the room? | **EUT on/off** scans with your product off, then on, and lists what rose. |
| Is the peak real? | **Is it real?** turns the gain down and checks that the peak drops with it. |
| How bad is it? | **Final measurement** reads peak, estimated quasi-peak and average at the worst peaks. |
| Which clock is it? | The **harmonic finder** matches peaks to the clocks on your board. |
| Does it come and go? | **Zero span** plots one frequency over time and shows how often it repeats. |
| Where on the board is it? | The **near-field probe** clicks faster as you get closer, and can fill in a heat map. |
| Did my fix work? | **Before and after** matches the peaks of two scans and shows the change in dB. |

| Measure the worst peaks | Work out a filter |
|:---:|:---:|
| <img src="images/fk-measure.webp" alt="Final measurement of six peaks, with the 48 MHz peak marked real" width="420"> | <img src="images/fk-filter.webp" alt="The filter calculator showing parts for a 120 MHz peak" width="420"> |
| Reads peak, estimated quasi-peak and average, and checks if a peak is real. | Gives starting values for a low-pass filter. |

[Track down a peak](docs/track-down-a-peak.md) goes through them in order.

## Limits built in

- **CISPR 32** Class A and Class B, radiated and conducted
- **FCC 15.109** Class A and Class B, radiated

The test planner covers more standards, for Australia and New Zealand, Europe and the USA. See [standards and limits](docs/standards-and-limits.md).

## Your data stays in plain files

Each saved scan is a folder with a report that opens in any browser, the trace and peaks as CSV, and the settings as JSON. See an [example report](examples/README.md).

## EMC calculator

It handles the sums that come up at the bench: unit conversion, field strength at another distance, filter values, the lengths that resonate, and microstrip impedance.

## Pre-compliance, not a certificate

- You still need an accredited lab. A clean scan does not promise a pass.
- Without a calibration, levels are marked uncalibrated and get no pass or fail.
- Quasi-peak levels are estimates. The radio is not a CISPR 16 receiver.
- It measures emissions only. It does not do immunity tests.

## What it runs on

- **A uConsole**, a pocket Linux computer by ClockworkPi.
- **An AIO V2 radio board**, which fits inside and adds an RTL-SDR receiver.
- **An antenna**, to scan the whole product, or **a near-field probe**, to move over the board.

### Other receivers

The RTL-SDR covers about 24 MHz to 1.77 GHz. Fieldkit can also read:

- **A HackRF One** over USB, for scans up to 6 GHz.
- **A Rigol DSA815** spectrum analyser over the network, for conducted scans from 150 kHz with a LISN.

Fieldkit is our software. The hardware is made by other people, who do not endorse Fieldkit.

## Guides

- [Your first scan](docs/first-scan.md)
- [Track down a peak](docs/track-down-a-peak.md)
- [Standards and limits](docs/standards-and-limits.md)
- [Calibration and corrections](docs/calibration.md)
- [Reports and files](docs/reports-and-files.md)
- [Questions](docs/faq.md)

## Credits

uConsole photo by [Masahiko OHKUBO](https://commons.wikimedia.org/w/index.php?curid=170291609), [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/). We put a Fieldkit screen in it. ClockworkPi makes the uConsole and does not endorse Fieldkit.

Made by [Impedance Works](https://impedance.works/?from=github).
