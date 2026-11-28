# Q5 · Song Loop: Sound → ADC → DAC → Sound

> **Bits & Volts — Round 1**

## Overview

Wire your **Q4 ADC** and **Q2 DAC** together into a full audio codec chain. A short song is sampled at **8000 samples/sec** as 6-bit numbers, then reconstructed back to audio. The goal is to maximise signal fidelity (SNR).

```
song.wav → Q4 SAR ADC → 6-bit codes → Q2 Bipolar DAC → out.wav
```

## What's new

- Real audio input instead of test patterns
- Capacitors allowed (first time in the event)
- Up to **6 op-amps** total across both converters
- Open-ended: any improvement raises the SNR

## Files

| File | Description |
|------|-------------|
| `Siliconiosis_Q5.asc` | LTspice circuit |
| `Siliconiosis_Q5.png` | Simulation output |
| `practice.wav` | Input audio |
| `out.wav` | Reconstructed audio output |

## Simulation Output

![Simulation Output](Siliconiosis_Q5.png)
