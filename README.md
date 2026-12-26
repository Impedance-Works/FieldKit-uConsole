<p align="center">
  <img src="images/banner.png" alt="Fieldkit running a scan on a uConsole" width="100%">
</p>

<h1 align="center">Fieldkit</h1>

<p align="center">
  <b>An EMC and radio toolkit for the uConsole.</b><br>
  Scan your board before you pay for lab time, then use the same radio for much more.
</p>

<p align="center">
  <a href="https://impedance.works/fieldkit/?from=github">Website</a> ·
  <a href="#the-apps">Apps</a> ·
  <a href="docs/README.md">Guides</a> ·
  <a href="examples/README.md">Example report</a> ·
  <a href="CONTRIBUTING.md">Help out</a>
</p>

> [!NOTE]
> **Coming soon.** There is nothing to download here yet, but you can read the guides and see an example report.
> Watch this repository to hear about the first release: **Watch > Custom > Releases**.

## The apps

<img src="images/fk-home.webp" alt="The Fieldkit home screen, with six folders of apps" width="100%">

Fieldkit starts as a full-screen launcher that you drive with the gamepad. The EMC tools come first, and the rest put the same radio to work when you are away from the bench.

| The Sky folder | The Hunt & survey folder |
|:---:|:---:|
| <img src="images/fk-sky.webp" alt="The Sky folder, showing ADS-B, Sky now, Satellites and Weather sat" width="420"> | <img src="images/fk-hunt.webp" alt="The Hunt and survey folder, showing Foxhunt, Site survey, Coverage and Wi-Fi scan" width="420"> |
| **ISM survey** | **Joulescope** |
| <img src="images/fk-ism.webp" alt="How busy each 2.4 GHz Wi-Fi channel is, over a waterfall" width="420"> | <img src="images/fk-joulescope.webp" alt="Live current, voltage and power from a Joulescope" width="420"> |

The ISM survey and Joulescope screens use simulated data.

### EMC Toolkit

| App | What it does | Needs |
|---|---|---|
| **Pre-scan** | Sweeps your product against a limit line | Radio, antenna |
| **Standards planner** | Lists the tests a product is likely to face in each market | |
| **Near-field probe** | Finds where on a board the noise comes from | Radio, probe |
| **Spectrum** | Shows a live spectrum and waterfall | Radio |
| **Harmonic finder** | Matches peaks to the clocks on your board | |
| **EMC calculator** | Works out units, field strength, filters, resonance and traces | |
| **RF timelapse** | Records a band for hours, so you can scrub back through it | Radio |
| **Soak test** | Sweeps for hours and logs each time something goes over the limit | Radio |
| **Serial** | Opens a USB serial console for bringing up a board | USB serial adapter |
| **Joulescope** | Measures current, voltage, power and energy | Joulescope |
| **Reports** | Opens your saved scans and reports | |
| **Instruments** | Keeps your antennas, probes, LISNs and their calibration | |
| **Signal generator** | Sends a test tone. For shielded rooms and bands you are licensed to use. | HackRF One |

### Sky

| App | What it does | Needs |
|---|---|---|
| **ADS-B** | Shows aircraft overhead on a live radar | Radio |
| **Sky now** | Shows the sun, moon, twilight and the next good satellite pass | |
| **Satellites** | Lists passes and shows where to point | |
| **Weather sat** | Receives weather pictures from Meteor-M satellites | Radio |
| **Amateur sats** | Decodes telemetry from amateur cubesats | Radio |
| **Sondes** | Tracks weather balloons and predicts where they land | Radio |
| **SSTV** | Receives slow-scan TV pictures, mostly from the ISS | Radio |

### Listen

| App | What it does | Needs |
|---|---|---|
| **FM radio** | Plays FM broadcast stations | Radio |
| **DAB+ radio** | Plays digital radio stations | Radio |
| **Scanner** | Scans UHF CB, airband and marine channels | Radio |
| **RF Explorer** | Finds what is on the air from 24 MHz to 1.7 GHz, and plays it | Radio |

### Decode

| App | What it does | Needs |
|---|---|---|
| **RF decoder** | Decodes nearby weather stations, sensors and remotes | Radio |
| **Ships** | Shows ships nearby on a live AIS radar | Radio |
| **APRS** | Puts amateur stations, weather and balloons on a map | Radio |
| **LoRa sniff** | Lists LoRa packets nearby. It reads the headers and does not decrypt anything. | LoRa |

### Hunt & survey

| App | What it does | Needs |
|---|---|---|
| **Foxhunt** | Helps you walk to a transmitter by its signal strength | Radio |
| **Site survey** | Logs radio levels on a map while you walk | Radio, GPS |
| **Coverage** | Maps LoRaWAN (The Things Network) and 4G coverage | LoRa, radio, GPS |
| **Wi-Fi scan** | Shows Wi-Fi networks, crowded channels and nearby Bluetooth | |
| **ISM survey** | Shows how busy the Wi-Fi, Bluetooth and ISM bands are, up to 6 GHz | HackRF One |
| **Trackers** | Spots Bluetooth trackers that stay with you | |

### Everyday

| App | What it does | Needs |
|---|---|---|
| **Mesh** | Sends and reads Meshtastic messages, and lists nodes | LoRa |
| **Nav** | Shows an offline map with your position and waypoints | GPS |
| **Trip** | Shows speed and distance, and saves GPX tracks | GPS |
| **Field log** | Keeps notes with the time, the place and what the kit was doing | |
| **Weather** | Shows forecast, rain radar and local sensors | Internet |
| **UniFi Protect** | Shows your cameras, and brings one up when it sees motion | UniFi Protect |
| **Browser** | A web browser you can drive with the gamepad | Internet |
| **Agents** | Shows your terminal and coding agent sessions | |
| **Imager** | Writes Pi, Linux and Windows images to USB sticks and SD cards | USB drive |

**Radio** means the RTL-SDR on the radio board. The same board has the LoRa radio and GPS.

Some apps are set up for Australia first: the forecast and rain radar, and the default APRS and DAB+ channels.

## EMC pre-compliance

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

Fieldkit stands on open-source work by other people. Thank you to all of them. They do not endorse Fieldkit.

These programs do the radio work behind many of the apps:

| Project | What Fieldkit uses it for | Licence |
|---|---|---|
| [rtl-sdr](https://github.com/osmocom/rtl-sdr) | Reading the RTL-SDR | GPL-2.0 |
| [HackRF tools](https://github.com/greatscottgadgets/hackrf) | Sweeping with the HackRF One | GPL-2.0 |
| [rtl_433](https://github.com/merbanan/rtl_433) | Decoding sensors and remotes | GPL-2.0 |
| [Dire Wolf](https://github.com/wb2osz/direwolf) | APRS and amateur satellite packets | GPL-2.0 |
| [readsb](https://github.com/wiedehopf/readsb) | Aircraft | GPL-3.0 |
| [rtl-ais](https://github.com/dgiardini/rtl-ais) | Ships | GPL-2.0 |
| [welle.io](https://github.com/AlbrechtL/welle.io) | DAB+ radio | GPL-2.0 |
| [SatDump](https://github.com/SatDump/SatDump) | Weather satellite pictures | GPL-3.0 |
| [RS](https://github.com/rs1729/RS) by rs1729 | Weather balloons | GPL-3.0 |

Data comes from:

- **Maps:** [Protomaps](https://protomaps.com), with map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)
- **Satellites:** [CelesTrak](https://celestrak.org) and [SatNOGS DB](https://db.satnogs.org)
- **Aircraft details:** [adsbdb](https://www.adsbdb.com)
- **Weather:** the Australian [Bureau of Meteorology](http://www.bom.gov.au)

Fieldkit itself is written in Rust, with [egui](https://github.com/emilk/egui) for its screens.

Something missing or wrong here? [Tell us](../../issues/new/choose) and we will fix it.

uConsole photo by [Masahiko OHKUBO](https://commons.wikimedia.org/w/index.php?curid=170291609), [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/). We put a Fieldkit screen in it. ClockworkPi makes the uConsole and does not endorse Fieldkit.

Made by [Impedance Works](https://impedance.works/?from=github).
