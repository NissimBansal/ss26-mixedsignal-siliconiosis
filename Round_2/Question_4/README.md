# Q4 — Octal Meter (Flash ADC Output Decode)

**Round 2 · Bits & Volts**

## What it does
Plugged the Q3 Flash ADC into the circuit. The simulation log printed digit voltages which, when decoded from octal to ASCII, revealed the flag.

## Circuit Details

| Parameter | Value |
|-----------|-------|
| Base circuit | Q3 Flash ADC |
| Op-amps used | **7** (UniversalOpAmp2, open-loop comparators) |
| Resistors | E24 resistor ladder (10 kΩ) |
| Output encoding | Octal → ASCII |

## Decode Steps

1. Run simulation → read `V(digit)` values from log
2. Convert digit voltages → octal digits
3. Octal → ASCII = **`BV{0CT4L_R34D}`**

## Files

| File | Description |
|------|-------------|
| `Siliconiosis_octal_meter.asc` | LTspice schematic |
| `Siliconiosis_octal_meter.log` | Simulation log (digit values) |
| `Siliconiosis_octal_meter.png` | Output screenshot |
| `meter.txt` | Decoded meter output |

## Output

![FLAG](Siliconiosis_octal_meter.png)
