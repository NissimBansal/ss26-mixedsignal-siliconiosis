# Siliconiosis · Mixed Signal Track

> **Silicon Sprint 2026** — Team Siliconiosis | Bits & Volts Event

LTspice-based mixed-signal design challenge — building DACs, ADCs, and audio codec chains, then using them to crack CTF-style signal puzzles.

---

## Round 1 · Build the Converters

| Question | Title | Description |
|----------|-------|-------------|
| [Q1](Round1/Q1/) | 4-bit DAC | Binary code → 0–3 V in 0.2 V steps |
| [Q2](Round1/Q2/) | 6-bit Bipolar DAC | 6-bit code → ±1.6 V bipolar output |
| [Q3](Round1/Q3/) | 3-bit Flash ADC | Voltage → 7 comparator outputs |
| [Q4](Round1/Q4/) | 6-bit SAR ADC | SAR loop using Q2 DAC as the judge |
| [Q5](Round1/Q5/) | Song Loop | Full audio codec: Q4 ADC + Q2 DAC |

---

## Round 2 · Signal Puzzles

| Challenge | Title | Requires |
|-----------|-------|----------|
| [01](Round2/01_look_closer/) | Look Closer | Audacity spectrogram |
| [02](Round2/02_backwards/) | Backwards | Audacity audio transforms |
| [03](Round2/03_hex_painter/) | Hex Painter | Q1 DAC × 2 |
| [04](Round2/04_octal_meter/) | Octal Meter | Q3 Flash ADC |
| [05](Round2/05_bipolar_beacon/) | Bipolar Beacon | Q2 Bipolar DAC |
| [06](Round2/06_song_loop/) | Song Loop | Q4 ADC + Q2 DAC |

---

## Tools

- [LTspice](https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html) — circuit simulation
- [Audacity](https://www.audacityteam.org/) — audio analysis & spectrogram view
