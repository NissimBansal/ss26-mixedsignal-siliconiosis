# Q6 — Song Loop (Spectrogram Flag)

**Round 2 · Bits & Volts**

## What it does
Plugged the Q5 ADC+DAC codec into the song loop circuit. The output WAV file, when viewed in Audacity's spectral view, revealed the flag.

## Circuit Details

| Parameter | Value |
|-----------|-------|
| Base circuit | Q5 full codec (Q4 SAR ADC + Q2 Bipolar DAC) |
| Op-amps used | **2** (1× comparator, 1× DAC buffer) |
| Resistors | E24 series |
| Capacitors | Used for anti-aliasing / reconstruction |
| Sample rate | 8000 samples/sec |
| Resolution | 6-bit |
| Output | `song_out.wav` — flag in spectrogram |

## Decode Steps

1. Run simulation → open `song_out.wav` in Audacity
2. Switch to Spectrogram view
3. Flag visible in frequency domain = **`BV{WRAP4K}`**

## Files

| File | Description |
|------|-------------|
| `Siliconiosis_song_loop.asc` | LTspice schematic |
| `Siliconiosis_song_loop.log` | Simulation log |
| `Siliconiosis_song_loop.png` | Spectrogram screenshot |
| `song.wav` | Input audio |
| `song_out.wav` | Output audio (flag in spectrogram) |

## Output

![FLAG](Siliconiosis_song_loop.png)
