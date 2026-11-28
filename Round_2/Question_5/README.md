# Q5 — Bipolar Beacon (Morse Code in Audio)

**Round 2 · Bits & Volts**

## What it does
Plugged the Q2 Bipolar DAC into the beacon circuit. The output WAV file contained a Morse code signal that decoded to the flag.

## Circuit Details

| Parameter | Value |
|-----------|-------|
| Base circuit | Q2 Bipolar DAC (R-2R + inverting amp) |
| Op-amps used | **1** (UniversalOpAmp2) |
| Resistors | E24 series (10 kΩ, 20 kΩ) |
| Output | `beacon_out.wav` — Morse code audio |

## Decode Steps

1. Run simulation → open `beacon_out.wav` in Audacity
2. Identify on/off pattern as Morse code
3. Morse → text = **`BV{S1X8IT}`**

## Files

| File | Description |
|------|-------------|
| `Siliconiosis_beacon.asc` | LTspice schematic |
| `Siliconiosis_beacon.log` | Simulation log |
| `Siliconiosis_beacon.png` | Waveform screenshot |
| `beacon_out.wav` | Output audio (Morse) |
| `b0–b5.txt` | Bit data files |

## Output

![FLAG](Siliconiosis_beacon.png)
