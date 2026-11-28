# Q2 — 6-bit Bipolar DAC

**Round 1 · Bits & Volts**

## What it does
Takes a 6-bit input `D5…D0` and outputs a bipolar voltage:
`OUT = (code − 32) × 50 mV` → ranges from −1.60 V (code 0) to +1.55 V (code 63)

## Circuit Details

| Parameter | Value |
|-----------|-------|
| Topology | R-2R Ladder + inverting summing amplifier |
| Op-amps used | **1** (UniversalOpAmp2) |
| Resistors | E24 series only (10 kΩ, 20 kΩ) |
| Reference | VREF = 3.2 V |
| Load | 10 kΩ |
| Supply | VCC = +5 V, VEE = −5 V |
| Resolution | 6-bit (64 levels) |
| Step size | 50 mV/LSB |

## Files

| File | Description |
|------|-------------|
| `Siliconiosis_Q2.asc` | LTspice schematic |
| `Siliconiosis_Q2.log` | Simulation log (c0–c63 measurements) |
| `Siliconiosis_Q2.png` | Output waveform |

## Output

![Simulation Output](Siliconiosis_Q2.png)
