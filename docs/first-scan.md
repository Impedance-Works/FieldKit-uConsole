# Your first scan

A pre-scan compares the noise from your product with a limit line. It finds likely problems early. It does not replace a test lab.

## What you need

- A uConsole with a radio board. See [what it runs on](../README.md#what-it-runs-on).
- An antenna, and a cable to the radio board.
- Your product, running the way a customer would run it. EMC people call it the EUT, the equipment under test.

## Set up the bench

1. Put the product on a table that is not metal, with its normal cables attached. Cables often radiate more than the board.
2. Put the antenna at a distance you can measure and repeat. Enter that distance in Setup.
3. Switch off what you can nearby: chargers, LED lights, spare monitors.
4. Pick the limit set. Not sure which one? Start with the [test planner](standards-and-limits.md#the-test-planner).

## Scan the empty room first

Radio stations, phones and Wi-Fi all show up in a scan. **EUT on/off** separates them from your product:

1. Switch the product off. Fieldkit sweeps and keeps the background.
2. Switch the product on. Fieldkit sweeps again.
3. You get a list of what rose by more than 6 dB. Those are your product's peaks.

Do both sweeps close together, because the background changes during the day.

## Scan the product

Start the sweep and let it run for several passes. Max hold keeps the highest level seen at each frequency, so it catches noise that comes and goes.

Then repeat the scan with:

- the antenna turned the other way (horizontal and vertical)
- the product turned to face each side
- the cables moved

## Read the result

Each peak is listed with its level, its limit and its margin, worst first.

| Result | Meaning |
|---|---|
| **PASS** | Every peak is under the limit by more than your margin. The margin is yours to set. |
| **MARGINAL** | Under the limit, but inside your margin. |
| **FAIL** | At least one peak is over the limit. |
| **UNCAL** | The radio is not calibrated, so there is no pass or fail. |

An uncalibrated scan is still useful. It shows which frequencies stand out, and whether a fix made them lower.

Next: [track down a peak](track-down-a-peak.md).
