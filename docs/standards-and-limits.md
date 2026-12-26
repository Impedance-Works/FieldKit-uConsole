# Standards and limits

## Built-in limit sets

| Limit set | Range | Limits at |
|---|---|---|
| CISPR 32 Class B, radiated | 30 MHz to 1 GHz | 3 m |
| CISPR 32 Class A, radiated | 30 MHz to 1 GHz | 10 m |
| CISPR 32 Class B, radiated above 1 GHz | 1 to 6 GHz | 3 m |
| FCC 15.109 Class B, radiated | 30 MHz to 1 GHz | 3 m |
| FCC 15.109 Class A, radiated | 30 MHz to 1 GHz | 10 m |
| CISPR 32 Class B, conducted | 150 kHz to 30 MHz | through a LISN |
| CISPR 32 Class A, conducted | 150 kHz to 30 MHz | through a LISN |

There are also survey ranges with no limit line, for a look around 433 MHz, 915 MHz or the whole band.

**Not every radio covers every range.** The RTL-SDR on the uConsole's radio board covers about 24 MHz to 1.77 GHz. See [other receivers](../README.md#other-receivers) for the rest.

### If you measure at another distance

Few benches have 10 m of space. Enter your real distance and Fieldkit moves the limit line to match. It assumes the field halves each time the distance doubles.

That is only roughly true up close, above all at the low end of the band. Treat results from 1 m or less as a comparison.

## The test planner

<img src="../images/fk-plan.webp" alt="The standards planner" width="720">

Answer a few questions and the planner lists the tests you are likely to face.

- **It asks about** the type of product, home or business use, power, fast clocks, any radio inside, and where you will sell it.
- **It covers** Australia and New Zealand, Europe and the USA.
- **For each test it shows** the standard in each market, and how far a Fieldkit scan can help.

| Type of product | Emissions standard (Europe) | Immunity standard (Europe) |
|---|---|---|
| Multimedia and IT | EN 55032 | EN 55035 |
| Household and tools | EN 55014-1 | EN 55014-2 |
| Industrial and lab | EN 55011 | EN 61326-1 or EN 61000-6-1/2 |
| Lighting | EN 55015 | EN 61547 |

The planner also covers mains harmonics and flicker, and the extra tests for products with a radio.

It is a planning guide, not legal advice. Standards change, so your test lab confirms the final list.

## What only a lab can do

Fieldkit measures emissions. It cannot do immunity tests such as static discharge, surge or strong radio fields. It cannot measure mains harmonics or flicker either.
