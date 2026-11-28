# Q4 · 6-bit SAR ADC

> **Bits & Volts — Round 1**

## Overview

Build the analog front-end for a **Successive Approximation Register (SAR) ADC**. Converts an input voltage (−1.6 V to +1.55 V) into a 6-bit code (0–63) — the exact inverse of Q2.

A provided SAR brain runs a binary search ("higher or lower?"). You build the **judge**: a DAC + comparator that answers each guess.

## How it works

```
Brain guess → Your DAC → Comparator → Answer back to Brain
```

The brain reads the comparator answer ~18 µs after each new guess.

## Constraints

- Input range: **−1.6 V to +1.55 V**
- Components: **E24 resistors only**, up to **3 op-amps**

## Files

| File | Description |
|------|-------------|
| `Siliconiosis_Q4.asc` | LTspice circuit |
| `Siliconiosis_Q4.png` | Simulation output |

## Simulation Output

![Simulation Output](Siliconiosis_Q4.png)
