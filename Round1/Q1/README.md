# Q1 · 4-bit DAC

> **Bits & Volts — Round 1**

## Overview

Build a 4-bit Digital-to-Analog Converter (DAC) in LTspice. The circuit takes a 4-bit binary input `D3 D2 D1 D0` and produces an output voltage:

$$\text{OUT} = \text{code} \times 0.2\text{ V}$$

| Code | Output |
|------|--------|
| 0    | 0.0 V  |
| 1    | 0.2 V  |
| …    | …      |
| 15   | 3.0 V  |

## Constraints

- Load: **10 kΩ**
- Components: **E24 resistors only**, up to **2 op-amps**

## Files

| File | Description |
|------|-------------|
| `Siliconiosis_Q1.asc` | LTspice circuit |
| `Siliconiosis_Q1.png` | Simulation output |

## Simulation Output

![Simulation Output](Siliconiosis_Q1.png)
