# Electronics Labs: Digital Logic & Circuit Analysis

**Seven hands-on hardware labs, from transistor-level logic gates and finite state machines to RC/RL transients and analog filters.** Each circuit was predicted by hand, simulated, built on a breadboard and measured with lab instruments.

`digital logic` · `CMOS` · `finite state machines` · `circuit analysis` · `filters` · `Logisim` · `QUCS` · `oscilloscope`

<p>
  <img src="docs/images/counter-7-segment-board.jpg" height="300" alt="Counter driving a 7-segment display on a breadboard">
  <img src="docs/images/ac-measurement-breadboard.jpg" height="300" alt="Filter circuit under oscilloscope probes">
</p>

*Left: counter → decoder → diode logic → 7-segment display. Right: an RLC band-pass filter being measured.*

## Highlights

- **From the transistor up:** the same logic function built from 74-series gate chips and again from discrete MOSFETs (CMOS).
- **Sequential logic:** a four-state FSM built from D flip-flops, and a counter-driven 7-segment display system.
- **Theory → simulation → hardware:** every analog circuit was predicted by hand, simulated in QUCS, built and measured.
- **Measurement error handled properly:** uncertainty propagated from instrument specifications; e.g. the Arduino's output resistance was characterised as ≈ 49 Ω ± 2 Ω.
- **Debugging documented:** each report records what went wrong and how it was fixed (missing pull-down resistors, electrical noise, layout).

## Digital logic

<img src="docs/images/fsm-schematic.png" width="520" alt="FSM schematic in Logisim">

| Report | Circuit | Concepts |
|---|---|---|
| [Combinational logic](digital-logic/lab1-combinational-logic.pdf) | 3-input function from logic-gate chips and from transistors | Boolean algebra, pull-up / pull-down networks |
| [K-maps & multiplexers](digital-logic/lab2-kmaps-and-multiplexers.pdf) | 4-input function minimised, then rebuilt around a multiplexer | K-maps, MUX-based logic |
| [Finite state machine](digital-logic/lab3-finite-state-machine.pdf) | Four-state FSM | State tables, D flip-flops, next-state logic |
| [Counter & 7-segment display](digital-logic/lab4-counter-and-7-segment-display.pdf) | Counter → 3:8 decoder → diode logic → display | Counters, decoders, diode AND gates |

## Circuit analysis

| Report | Circuit | Key method |
|---|---|---|
| [DC measurements](circuit-analysis/lab1-dc-measurements.pdf) | Resistor networks, Thévenin equivalents, LEDs in series / parallel | Kirchhoff's laws, error propagation |
| [Time-dependent circuits](circuit-analysis/lab2-time-dependent-circuits.pdf) | RL and RC transients; diode rectifier with smoothing capacitor | Time constant τ: theory vs simulation vs oscilloscope |
| [AC measurements](circuit-analysis/lab3-ac-measurements.pdf) | RL high-pass, RC low-pass, RLC band-pass filters | Transfer functions, cut-off frequency, Bode plots |

Each PDF contains schematics, simulations, photos of the build, measurements and a write-up of results.

**Tools:** Logisim · QUCS · Arduino Uno · multimeter · PicoScope oscilloscope · 74-series logic · MOSFETs

## Background

Completed individually in two KTH Royal Institute of Technology courses: **IE1204 Digital Design** (autumn 2025) and **IE1206 Embedded Electronics** (spring 2026). Lab specifications came from the courses; the designs, builds, measurements and reports are my own. Personal details have been removed from the reports.

---
*Raghav Vijay · BSc Information and Communication Technology, KTH · [github.com/raghav-vjay](https://github.com/raghav-vjay)*
