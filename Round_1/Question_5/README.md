# Q5 — Song Loop: Audio Codec Chain

**Round 1 · Bits & Volts**

## What it does
Chains the Q4 SAR ADC and Q2 Bipolar DAC into a full audio codec. A song is sampled at 8000 samples/sec as 6-bit numbers, then reconstructed back to audio.

```
practice.wav → Q4 SAR ADC → 6-bit codes → Q2 Bipolar DAC → out.wav
```

## Circuit Details

| Parameter | Value |
|-----------|-------|
| Op-amps used | **2** (1× DAC buffer from Q2, 1× comparator from Q4) |
| Resistors | E24 series only |
| Capacitors | Allowed (first time in event) |
| Sample rate | 8000 samples/sec |
| Resolution | 6-bit |
| Input range | −1.6 V to +1.55 V |
| Supply | VCC = +5 V, VEE = −5 V |

## Files

| File | Description |
|------|-------------|
| `Siliconiosis_Q5.asc` | LTspice schematic |
| `Siliconiosis_Q5.log` | Simulation log |
| `Siliconiosis_Q5.png` | Output waveform |
| `practice.wav` | Input audio |
| `out.wav` | Reconstructed audio output |

## Output

![Simulation Output](Siliconiosis_Q5.png)
