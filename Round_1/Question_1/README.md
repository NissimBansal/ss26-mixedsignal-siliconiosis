# Q1 — 4-bit DAC

**Round 1 · Bits & Volts**

## What it does
Takes a 4-bit binary input `D3 D2 D1 D0` and outputs a voltage:
`OUT = code × 0.2 V` → ranges from 0.0 V (code 0) to 3.0 V (code 15)

## Circuit Details

| Parameter | Value |
|-----------|-------|
| Topology | R-2R Ladder DAC |
| Op-amps used | **1** (UniversalOpAmp2 — output buffer) |
| Resistors | E24 series only (10 kΩ, 20 kΩ) |
| Load | 10 kΩ |
| Supply | VCC = +5 V, VEE = −5 V |
| Resolution | 4-bit (16 levels) |
| Step size | 200 mV/LSB |

## Files

| File | Description |
|------|-------------|
| `Siliconiosis_Q1.asc` | LTspice schematic |
| `Siliconiosis_Q1.log` | Simulation log (c0–c15 measurements) |
| `Siliconiosis_Q1.png` | Output waveform |

## Output

![Simulation Output](Siliconiosis_Q1.png)
