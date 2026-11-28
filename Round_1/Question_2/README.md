# Q2 · 6-bit Bipolar DAC

> **Bits & Volts — Round 1**

## Overview

Build a 6-bit bipolar DAC in LTspice. Takes a 6-bit input `D5…D0` and produces:

$$\text{OUT} = (\text{code} - 32) \times 50\text{ mV}$$

| Code | Output   |
|------|----------|
| 0    | −1.60 V  |
| 32   |  0.00 V  |
| 63   | +1.55 V  |

## Constraints

- Load: **10 kΩ**
- Reference: **VREF = 3.2 V** provided
- Components: **E24 resistors only**, up to **3 op-amps**

## Files

| File | Description |
|------|-------------|
| `Siliconiosis_Q2.asc` | LTspice circuit |
| `Siliconiosis_Q2.png` | Simulation output |

## Simulation Output

![Simulation Output](Siliconiosis_Q2.png)
