# Track down a peak

You have a peak near or over the limit. Work through these in order.

## 1. Is it real?

A strong signal can overload a small radio, which then shows peaks that do not exist.

**Is it real?** measures the peak, turns the gain down by about 10 dB, and measures again. A real signal drops by about the same amount. A false one usually does not.

| Answer | What to do |
|---|---|
| Real | Carry on. |
| Suspect (overload) | Lower the gain, or filter out the strong signal, and scan again. |
| Unclear | The peak is too close to the noise floor. Move the antenna closer. |

## 2. Measure it properly

<img src="../images/fk-measure.webp" alt="Final measurement of six peaks, with the 48 MHz peak marked real" width="720">

The sweep is quick, so it is rough. **Final measurement** stops on each of the worst peaks and reads three levels, using the bandwidths from CISPR 16-1-1:

- **Peak**: the highest level.
- **Quasi-peak**: counts noise that repeats often more than noise that is rare. Most limits below 1 GHz use it.
- **Average**: the steady level.

Each one is compared with its own limit line. The quasi-peak level is an estimate, because the radio is not a CISPR 16 receiver.

## 3. Which clock is it?

<img src="../images/fk-harm2.webp" alt="Peaks matched to a 12 MHz USB crystal" width="720">

Digital noise often sits at exact multiples of a clock. Enter the clocks on your board, such as crystals, Ethernet and switching supplies. The **harmonic finder** then:

- names the peaks it can explain, such as "12th harmonic of 25 MHz"
- ranks the clocks by how much margin their harmonics use up
- shows which peaks no clock explains

A match is a strong hint, not proof. Two clocks can share a harmonic. If you can, stop one clock and see if the peak goes away.

## 4. Does it come and go?

**Zero span** stays on one frequency and plots its level over time, with one point per millisecond. If the noise repeats, Fieldkit shows how often. That can point to a display refresh, a radio burst or a polling loop.

## 5. Where on the board is it?

Swap the antenna for a near-field probe and set the marker to the peak.

- **Live** shows a large level meter and clicks faster as the level rises, so you can watch the board and not the screen.
- **Map** lays a grid over the board, or over your own photo of it. Hold the probe at each spot and press A to fill in a heat map.

Probe levels are for comparing one spot with another. You cannot compare them with a limit line.

## 6. Did the fix work?

Save a scan, change one thing, and scan again. Put both runs in the same project and Fieldkit matches their peaks. You see how many dB each one moved, which are new and which are gone.

Keep the antenna, distance, cables and gain the same, or the difference means little.
