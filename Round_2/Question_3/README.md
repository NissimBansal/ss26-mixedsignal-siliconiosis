# Q3 — Hex Painter (DAC XY Plot)

**Round 2 · Bits & Volts**

## What it does
Plugged the Q1 4-bit DAC into both X and Y channels of the circuit, then plotted the DAC output as an XY waveform. The flag appeared as a drawn image.

## Circuit Details

| Parameter | Value |
|-----------|-------|
| Base circuit | Q1 DAC (R-2R Ladder) |
| Op-amps used | **1** (UniversalOpAmp2 buffer) |
| Resistors | E24 series (10 kΩ, 20 kΩ) |
| Output | OUTX and OUTY traced as XY plot |

## Files

| File | Description |
|------|-------------|
| `Siliconiosis_hex_painter.asc` | LTspice schematic |
| `Siliconiosis_hex_painter.log` | Simulation log |
| `Siliconiosis_hex_painter.png` | XY plot output (flag) |
| `x.hex`, `y.hex` | Hex coordinate data |
| `x_d0–x_d3.txt`, `y_d0–y_d3.txt` | Bit-level data files |

## Output

![Flag](Siliconiosis_hex_painter.png)
