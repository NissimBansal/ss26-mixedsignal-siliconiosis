# Q3 — 3-bit Flash ADC

**Round 1 · Bits & Volts**

## What it does
Reads an input voltage VIN (0–3.2 V) and drives 7 comparator outputs T1…T7.
Output `Tk` goes HIGH when `VIN > k × 0.4 V`. The count of HIGH outputs gives the digital code (0–7).

## Circuit Details

| Parameter | Value |
|-----------|-------|
| Topology | Flash ADC (parallel comparators) |
| Op-amps used | **7** (UniversalOpAmp2 — open-loop as comparators) |
| Resistors | E24 series only (10 kΩ resistor ladder for reference taps) |
| Reference | VREF = 3.2 V |
| Input range | 0 to 3.2 V |
| Supply | VCC = +5 V, VEE = −5 V |
| Resolution | 3-bit (8 levels) |
| Threshold step | 400 mV per level |

## Files

| File | Description |
|------|-------------|
| `Siliconiosis_Q3.asc` | Main LTspice schematic |
| `Siliconiosis_Q3_bonus.asc` | Bonus variant |
| `Siliconiosis_Q3.log` | Simulation log |
| `Siliconiosis_Q3.png` | Main output |
| `Siliconiosis_Q3_bonus.png` | Bonus output |

## Output

![Simulation Output](Siliconiosis_Q3.png)

![Bonus Output](Siliconiosis_Q3_bonus.png)
