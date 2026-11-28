# Siliconiosis · Mixed Signal Track

> **Silicon Sprint 2026** — Team Siliconiosis | Bits & Volts Event

LTspice-based mixed-signal design challenge — building DACs, ADCs, and audio codec chains, then using them to crack CTF-style signal puzzles.

---

## Round 1 · Build the Converters

| Question | Title | Description |
|----------|-------|-------------|
| [Question_1](Round_1/Question_1/) | 4-bit DAC | Binary code → 0–3 V in 0.2 V steps |
| [Question_2](Round_1/Question_2/) | 6-bit Bipolar DAC | 6-bit code → ±1.6 V bipolar output |
| [Question_3](Round_1/Question_3/) | 3-bit Flash ADC | Voltage → 7 comparator outputs |
| [Question_4](Round_1/Question_4/) | 6-bit SAR ADC | SAR loop using Q2 DAC as the judge |
| [Question_5](Round_1/Question_5/) | Song Loop | Full audio codec: Q4 ADC + Q2 DAC |

---

## Round 2 · Signal Puzzles

| Question | Title | Requires |
|----------|-------|----------|
| [Question_1](Round_2/Question_1/) | Look Closer | Audacity spectrogram |
| [Question_2](Round_2/Question_2/) | Backwards | Audacity audio transforms |
| [Question_3](Round_2/Question_3/) | Hex Painter | Q1 DAC × 2 |
| [Question_4](Round_2/Question_4/) | Octal Meter | Q3 Flash ADC |
| [Question_5](Round_2/Question_5/) | Bipolar Beacon | Q2 Bipolar DAC |
| [Question_6](Round_2/Question_6/) | Song Loop | Q4 ADC + Q2 DAC |

---

## Circuit Summary

| Question | Topology | Op-amps | Key Components |
|----------|----------|---------|----------------|
| R1 Q1 | R-2R Ladder DAC | 1 | E24 resistors (10k, 20k) |
| R1 Q2 | R-2R + Inverting Amp | 1 | E24 resistors, VREF = 3.2V |
| R1 Q3 | Flash ADC | 7 (open-loop comparators) | Resistor ladder (10k) |
| R1 Q4 | SAR ADC (DAC + comparator) | 1 | E24 resistors, SAR brain provided |
| R1 Q5 | Full codec (Q4 + Q2) | 2 | Capacitors, 8kSps, 6-bit |
| R2 Q3 | Q1 DAC × XY plot | 1 | — |
| R2 Q4 | Q3 Flash ADC | 7 | Octal decode |
| R2 Q5 | Q2 Bipolar DAC | 1 | Morse decode |
| R2 Q6 | Q5 codec | 2 | Spectrogram decode |

---

## Tools

- [LTspice](https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html) — circuit simulation
- [Audacity](https://www.audacityteam.org/) — audio analysis & spectrogram view
