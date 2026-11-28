# Q5 — Song Loop

**Round 1 · Bits & Volts**

Chains Q4 (SAR ADC) and Q2 (Bipolar DAC) into a full audio codec.

```
practice.wav → Q4 ADC → 6-bit codes → Q2 DAC → out.wav
```

| Component | Detail |
|-----------|--------|
| Op-amps | 2 (1× comparator + 1× DAC buffer) |
| Resistors | E24 series |
| Capacitors | Used for filtering |

## Circuit

![Circuit](Q5_block_diagram.png)

## Output

![Simulation Output](Siliconiosis_Q5.png)
