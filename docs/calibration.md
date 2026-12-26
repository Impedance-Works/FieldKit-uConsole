# Calibration and corrections

A small radio reports how strong a signal is compared with its own full scale. A limit line is in dBµV/m. Three corrections join the two:

```
field strength = radio reading + radio calibration + antenna factor + cable loss
   (dBµV/m)          (dB)              (dB)              (dB/m)          (dB)
```

Without the radio calibration, Fieldkit marks the scan **UNCAL** and gives no pass or fail.

## Calibrate the radio

The guided calibration needs a source with a known level, and an attenuator between it and the radio. It works with:

- **a signal generator**, which you set by hand to each frequency Fieldkit asks for
- **a comb generator**, whose lines Fieldkit finds in one sweep

Each gain setting has its own calibration, so use the same gain when you scan. When you calibrate again, the old table is kept as a backup.

## Antenna, probe and cable

Tables are plain CSV files with a frequency in MHz and a value in dB:

```csv
# freq_mhz,db
30,0.3
100,0.6
300,1.1
1000,2.2
```

That one is an [example cable](../examples/cable-example.csv) with made-up numbers. Fieldkit fills in the values between your points. Use the table that came with your antenna, and measure your own cable if you can.

These are built in, using typical figures from the maker's data. Your own unit will differ a little.

| Built-in table | Use |
|---|---|
| TekBox TBMA1B biconical antenna, at 3 m | Radiated scans |
| TekBox H20, H10 and H5 probes | Near field, magnetic |
| TekBox E5 probe | Near field, electric |
| 50 µH LISN, with or without a 10 dB limiter | Conducted scans |

TekBox makes this gear and does not endorse Fieldkit.

## How far to trust it

Even a calibrated bench scan can be many dB away from a lab result. The room reflects signals, the antenna is close, and there is no turntable. Leave plenty of margin.

The best check is a product you have already taken to a lab. Scan it on your bench and compare the two.
