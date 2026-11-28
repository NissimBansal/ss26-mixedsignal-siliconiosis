# Q4 — 6-bit SAR ADC

**Round 1 · Bits & Volts**

## What it does
Analog front-end for a Successive Approximation Register (SAR) ADC. Converts VIN (−1.6 V to +1.55 V) into a 6-bit code — the inverse of Q2.

A provided SAR brain runs a binary search; this circuit is the **judge**: a DAC + comparator that answers each guess.

```
Brain guess → DAC → Comparator (CMP) → Answer back to Brain
```

## Circuit Details

| Parameter | Value |
|-----------|-------|
| Topology | R-2R Ladder DAC + open-loop comparator |
| Op-amps used | **1** (UniversalOpAmp2 — comparator stage) |
| Resistors | E24 series only (10 kΩ, 20 kΩ, 30 kΩ) |
| Reference | VREF = 3.2 V |
| Input range | −1.6 V to +1.55 V |
| Supply | VCC = +5 V, VEE = −5 V |
| Resolution | 6-bit (64 codes) |
| Conversion time | 125 µs per sample (6 bit-trials × ~19 µs + overhead) |

## Files

| File | Description |
|------|-------------|
| `Siliconiosis_Q4.asc` | LTspice schematic |
| `Siliconiosis_Q4.log` | Simulation log (c0–c63 code measurements) |
| `Siliconiosis_Q4.png` | Output waveform |

## Output

![Simulation Output](Siliconiosis_Q4.png)
