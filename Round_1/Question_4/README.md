# Q4 — 6-bit SAR ADC

**Round 1 · Bits & Volts**

Analog front-end for a SAR ADC — a DAC + comparator that answers the brain's binary-search guesses.

```
Brain guess → DAC → Comparator → Answer back to Brain
```

| Component | Detail |
|-----------|--------|
| Topology | R-2R DAC + open-loop comparator |
| Op-amps | 1 |
| Resistors | 10 kΩ, 20 kΩ, 30 kΩ (E24) |

## Circuit

![Circuit](Q4_block_diagram.png)

## Output

![Simulation Output](Siliconiosis_Q4.png)
