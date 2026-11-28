# Q3 · 3-bit Flash ADC

> **Bits & Volts — Round 1**

## Overview

Build a 3-bit flash Analog-to-Digital Converter in LTspice. The circuit reads an input voltage `VIN` (0–3.2 V) and drives **seven comparator outputs** `T1…T7`:

- Output `Tk` is **HIGH** when `VIN > k × 0.4 V`, **LOW** otherwise
- The count of HIGH outputs gives the digital code (0–7)

## Constraints

- Input range: **0 to 3.2 V**
- Components: **E24 resistors only**, up to **7 op-amps** (used open-loop as comparators)

## Files

| File | Description |
|------|-------------|
| `Siliconiosis_Q3.asc` | Main LTspice circuit |
| `Siliconiosis_Q3_bonus.asc` | Bonus variant |
| `Siliconiosis_Q3.png` | Simulation output |
| `Siliconiosis_Q3_bonus.png` | Bonus simulation output |

## Simulation Output

![Simulation Output](Siliconiosis_Q3.png)

![Bonus Simulation Output](Siliconiosis_Q3_bonus.png)
