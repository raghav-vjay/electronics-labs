# Electronics Labs: Digital Logic & Circuit Analysis

**Seven hands-on hardware labs, from wiring logic gates out of single transistors to measuring analog filters on an oscilloscope.**

I study ICT, and most of my work is software, but I wanted to understand what actually happens underneath. In these labs I worked out every circuit by hand first, simulated it, built it on a breadboard and then measured it. The interesting part was always the comparison: how close do theory, simulation and the real circuit get, and why aren't they identical?

`digital logic` · `CMOS` · `finite state machines` · `circuit analysis` · `filters` · `Logisim` · `QUCS` · `oscilloscope`

<p>
  <img src="docs/images/counter-7-segment-board.jpg" height="300" alt="Counter driving a 7-segment display on a breadboard">
  <img src="docs/images/ac-measurement-breadboard.jpg" height="300" alt="Filter circuit under oscilloscope probes">
</p>

*Left: a counter driving a 7-segment display through a decoder and diode logic. Right: an RLC band-pass filter being measured.*

## Theory vs. simulation vs. the real thing

The core of every analog lab: predict a value on paper, check it in the QUCS simulator, then measure the real circuit with a PicoScope.

| Circuit | Quantity | Calculated | Simulated | Measured |
|---|---|---|---|---|
| RL circuit (1 kΩ, 10 mH) | time constant τ | 10 µs | 9.99 µs | 9.31 µs |
| Two inductors in parallel | τ | 5 µs | – | 4.53 µs |
| Two inductors in series | τ | 20 µs | – | 18.97 µs |
| RC circuit (10 kΩ, 1 nF) | time constant τ | 10 µs | 9.94 µs | 11.54 µs |
| RL high-pass filter | cut-off frequency | 15.9 kHz | 15.9 kHz | ≈ 17 kHz |
| RC low-pass filter | cut-off frequency | 5.31 kHz | 5.31 kHz | ≈ 4.5 kHz* |
| RLC band-pass filter | centre frequency | 5.03 kHz | – | ≈ 5.3 kHz |

\*The lab had no 3 nF capacitor, so I built one from three 1 nF capacitors in parallel.

## Digital logic

### Lab 1 · Logic from gates, then from transistors

The same Boolean function built twice: first from 74-series gate chips, then from individual MOSFETs wired as a CMOS pull-up/pull-down network.

| Gate-level design (Logisim) | CMOS design, by hand | Transistor version on the breadboard |
| :---: | :---: | :---: |
| <img src="docs/images/gates-logisim.png" width="260" alt="Gate-level schematic"> | <img src="docs/images/cmos-transistor-sketch.jpg" width="180" alt="Hand-drawn CMOS schematic"> | <img src="docs/images/mosfet-build.jpg" width="260" alt="MOSFET circuit on a breadboard"> |

### Lab 2 · K-maps and multiplexers

A 4-input function minimised with Karnaugh maps, then rebuilt around a multiplexer to use as few chips as possible.

<img src="docs/images/mux-logisim.png" width="420" alt="Multiplexer-based logic in Logisim">

### Lab 3 · A finite state machine

A four-state machine with two inputs. I went from the state diagram to a state table, derived the next-state logic, and built it with D flip-flops and multiplexers.

| State diagram | Logisim implementation | Built circuit |
| :---: | :---: | :---: |
| <img src="docs/images/fsm-state-diagram.png" width="250" alt="State diagram"> | <img src="docs/images/fsm-schematic.png" width="300" alt="FSM schematic in Logisim"> | <img src="docs/images/fsm-build.jpg" width="150" alt="FSM on a breadboard"> |

### Lab 4 · Counter and 7-segment display

A counter feeds a 3-to-8 decoder, and a network of diodes turns the decoder outputs into the segment patterns on the display (the photo at the top of this page).

<img src="docs/images/display-system-sketch.jpg" width="380" alt="Hand-drawn system design: counter, decoder, diode matrix, display">

## Circuit analysis

### Lab 1 · DC measurements

Resistor networks, Thévenin equivalents and LEDs in series and parallel. I checked Kirchhoff's laws against the measurements and carried the uncertainty through every calculation; the yellow LED, for example, used 28.7 ± 1.6 mW.

<img src="docs/images/dc-led-circuit.jpg" width="380" alt="LED circuit driven by an Arduino">

### Lab 2 · Time-dependent circuits

How fast inductors and capacitors charge and discharge, and a diode rectifier that turns AC into (almost) DC.

| RL circuit: simulation | RL circuit: oscilloscope |
| :---: | :---: |
| <img src="docs/images/rl-simulation.png" width="380" alt="QUCS simulation of the RL circuit"> | <img src="docs/images/rl-oscilloscope.png" width="380" alt="Oscilloscope reading of the RL circuit"> |

| Rectifier: simulated output | Rectifier with smoothing capacitor: measured |
| :---: | :---: |
| <img src="docs/images/rectifier-simulation.png" width="380" alt="Half-wave rectifier simulation"> | <img src="docs/images/rectifier-smoothed-oscilloscope.png" width="380" alt="Smoothed rectifier output on the oscilloscope"> |

### Lab 3 · AC measurements and filters

Three filters, each identified from its frequency response: RL high-pass, RC low-pass and RLC band-pass.

| RL high-pass: simulated response | RLC band-pass: simulated response |
| :---: | :---: |
| <img src="docs/images/rl-highpass-bode.png" width="380" alt="Bode plot of the RL high-pass filter"> | <img src="docs/images/rlc-bandpass-bode.png" width="380" alt="Bode plot of the RLC band-pass filter"> |

My favourite part: feeding a **5 kHz square wave** into the band-pass filter tuned to about 5 kHz. A square wave is really a sum of sine waves at 5, 15, 25 kHz and so on, and the filter lets mainly the 5 kHz one through, so a nearly pure sine wave comes out. The frequency spectrum (FFT) shows those harmonics directly.

| Square wave in (blue), sine out (red) | Spectrum of the square wave |
| :---: | :---: |
| <img src="docs/images/square-wave-through-bandpass.png" width="380" alt="Square wave in, sine wave out"> | <img src="docs/images/square-wave-spectrum.png" width="380" alt="FFT showing odd harmonics"> |

## Skills these labs show

| Skill | Where you can see it |
|---|---|
| **Digital design** | Boolean algebra, K-map minimisation, multiplexer logic, state machines with flip-flops |
| **How transistors make logic** | CMOS pull-up / pull-down networks built from discrete MOSFETs |
| **Circuit analysis** | Kirchhoff's laws, Thévenin equivalents, RC/RL transients, transfer functions |
| **Signals** | Filters, Bode plots, the Fourier spectrum of a square wave |
| **Simulation tools** | Logisim (digital), QUCS (analog) |
| **Lab practice** | Breadboarding, Arduino as a signal source, PicoScope, multimeter, error propagation |
| **Debugging hardware** | Each report records what went wrong (missing pull-down resistors, noise, a wrong resistor) and how I fixed it |

## The reports

| Digital logic | Circuit analysis |
|---|---|
| [Lab 1 · Combinational logic](digital-logic/lab1-combinational-logic.pdf) | [Lab 1 · DC measurements](circuit-analysis/lab1-dc-measurements.pdf) |
| [Lab 2 · K-maps & multiplexers](digital-logic/lab2-kmaps-and-multiplexers.pdf) | [Lab 2 · Time-dependent circuits](circuit-analysis/lab2-time-dependent-circuits.pdf) |
| [Lab 3 · Finite state machine](digital-logic/lab3-finite-state-machine.pdf) | [Lab 3 · AC measurements](circuit-analysis/lab3-ac-measurements.pdf) |
| [Lab 4 · Counter & 7-segment display](digital-logic/lab4-counter-and-7-segment-display.pdf) | |

Each one has the full working: calculations, schematics, simulations, photos and measurements.

## Background

I did these labs individually in two KTH Royal Institute of Technology courses: **IE1204 Digital Design** (autumn 2025) and **IE1206 Embedded Electronics** (spring 2026). The lab specifications came from the courses; the designs, builds, measurements and reports are mine. Personal details have been removed from the reports.

---
*Raghav Vijay · BSc Information and Communication Technology, KTH · [github.com/raghav-vjay](https://github.com/raghav-vjay)*
