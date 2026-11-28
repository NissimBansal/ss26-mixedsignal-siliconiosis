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

## Tools

- [LTspice](https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html) — circuit simulation
- [Audacity](https://www.audacityteam.org/) — audio analysis & spectrogram view
