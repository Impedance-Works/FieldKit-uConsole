# Example report

This is a scan saved by Fieldkit. **The data comes from the built-in simulator. It is not a real product.**

<img src="../images/report.webp" alt="A report for a simulated board, over the limit at 48 MHz" width="640">

## What it shows

- The limit set is CISPR 32 Class B, radiated, at 3 m.
- The result is **FAIL**. The peak at 48 MHz is 6.0 dB over the limit.
- The peaks at 96, 144, 192, 240 and 288 MHz are multiples of 48 MHz, so they could share one source. Start there.
- The wide hump around 75 MHz is not a clock harmonic. Wide noise like this often comes from a switching supply.

## The files

GitHub shows the code of an HTML file, not the page. Download `report.html` and open it in a browser.

- [report.html](example-board/report.html)
- [trace.csv](example-board/trace.csv)
- [peaks.csv](example-board/peaks.csv)
- [meta.json](example-board/meta.json)

[Reports and files](../docs/reports-and-files.md) explains each column.

[cable-example.csv](cable-example.csv) is a sample cable loss file. See [calibration and corrections](../docs/calibration.md). Do not use its numbers for your own cable.
