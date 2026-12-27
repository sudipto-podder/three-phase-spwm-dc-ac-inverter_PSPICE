# Full-Bridge Three-Phase DC-AC Inverter using PWM with an Oscillator-Generated Reference Sinusoid

> A PSpice design of a three-phase SPWM inverter that **creates its own three-phase reference signals** — no external function generator. A Wien bridge oscillator and two op-amp phase shifters supply the 50 Hz, 120°-spaced references that drive a six-MOSFET bridge from a single DC source.

**Course:** EEE 208 (S) — Electronic Circuits II Laboratory, Department of EEE, BUET
**Section / Group:** A1 / 01 (Level-2, Term-2)
**Tool:** OrCAD PSpice 9.2

<p align="center">
  <img src="images/fig_final_circuit.png" alt="Complete PSpice schematic of the three-phase inverter" width="85%">
  <br><em>Complete schematic: reference generation → PWM comparators → MOSFET bridge → LC filter → Y-connected load</em>
</p>

---

## Table of Contents

1. [Overview](#overview)
2. [Key Results](#key-results)
3. [System Architecture](#system-architecture)
4. [Design Details](#design-details)
   - [Wien bridge oscillator (Phase A)](#1-wien-bridge-oscillator-phase-a-reference)
   - [Phase shifters (Phases B and C)](#2-phase-shifters-phases-b-and-c)
   - [Carrier and PWM generation](#3-triangular-carrier-and-pwm-generation)
   - [Three-phase MOSFET bridge](#4-three-phase-mosfet-bridge)
   - [LC output filter and load](#5-lc-output-filter-and-load)
5. [Design Parameters at a Glance](#design-parameters-at-a-glance)
6. [Simulation Results](#simulation-results)
7. [Getting Started](#getting-started)
8. [How the Results Were Measured](#how-the-results-were-measured)
9. [Repository Structure](#repository-structure)
10. [Limitations](#limitations)
11. [Future Work](#future-work)
12. [Team](#team)
13. [References](#references)

---

## Overview

Most industrial machinery and power distribution runs on three-phase AC, while batteries, solar panels and fuel cells supply only DC. An inverter bridges that gap, and sinusoidal PWM (SPWM) is the standard way to shape its output.

In a typical lab design, the three reference sine waves that SPWM needs are supplied by external function generators and treated as ideal sources. **This project treats reference generation as part of the circuit design problem itself:**

- A **Wien bridge oscillator** (uA741) self-generates a stable 50 Hz sine wave — the Phase-A reference.
- Two **op-amp all-pass phase shifters** derive the Phase-B and Phase-C references at ∓120° from it.
- Six **op-amp comparators** compare the three references with a shared 1 kHz triangular carrier to produce complementary PWM gate signals.
- Six **IRF140 power MOSFETs** (with D1N3606 clamp diodes) form a three-phase full bridge on a 20 V DC bus.
- Three **LC low-pass filters** recover three balanced 50 Hz sinusoids feeding a Y-connected resistive load.

Everything — signal generation included — is simulated in a single PSpice schematic.

## Key Results

| Metric | Result |
|---|---|
| Output frequency | 50 Hz (dominant single spectral line) |
| Phase spacing between line voltages | 118.8°, 120.1°, 121.1° (ideal: 120°) |
| Peak line-to-line voltage | ≈ 9.4 V |
| Peak phase current (1 kΩ per phase, Y-connected) | ≈ 5.3 mA |
| Line voltages / line currents | Equal to 2 / 3 significant figures respectively |
| Total harmonic distortion (THD) of V(A,B) | **2.7 %** (PSpice Fourier analysis, 10 harmonics) |
| Output power (3·Î²·R, peak-current basis) | ≈ 84.27 mW |

> **Note on power:** the 84.27 mW figure uses the *peak* phase current (3 × (5.3 mA)² × 1 kΩ). Average (RMS-based) power is half of that, ≈ 42 mW. Quote whichever definition you need, but state the basis.

## System Architecture

```mermaid
flowchart LR
    OSC["Wien Bridge Oscillator<br/>50 Hz · Phase-A ref (A_ref)"]
    PSB["Phase Shifter 1<br/>−120° → B_ref"]
    PSC["Phase Shifter 2<br/>+120° (= −240°) → C_ref"]
    CMP["PWM Comparators<br/>3 phases × complementary pair"]
    CAR["Triangular Carrier<br/>1 kHz, ±12 V"]
    BR["Three-Phase Bridge<br/>6 × IRF140 + D1N3606"]
    DC["20 V DC bus"]
    LC["LC Filters<br/>L = 1 H, C = 10.132 µF"]
    OUT["Balanced 3-phase output<br/>50 Hz · Y-connected 1 kΩ load"]

    OSC --> PSB
    OSC --> PSC
    OSC --> CMP
    PSB --> CMP
    PSC --> CMP
    CAR --> CMP
    CMP --> BR
    DC --> BR
    BR --> LC --> OUT
```

## Design Details

### 1. Wien bridge oscillator (Phase-A reference)

A uA741 in the standard Wien bridge configuration. The RC lead-lag network sets the frequency:

$$f = \frac{1}{2\pi RC}$$

With R₁ = R₂ = R = 1 kΩ and f = 50 Hz, **C₁ = C₂ = C = 3.1831 µF**. Sustained oscillation (Barkhausen criterion) requires a gain of 3, i.e. R₃/R₄ = 2, so **R₄ = 1 kΩ and R₃ = 2 kΩ**.

<p align="center">
  <img src="images/fig_oscillator_schematic.png" alt="Wien bridge oscillator" width="48%">
  <img src="images/fig_oscillator_output.png" alt="Oscillator output" width="48%">
</p>

The output settles to a ≈ 6.7 V-peak, 50 Hz sine wave.

### 2. Phase shifters (Phases B and C)

Both phase shifters are uA741 all-pass stages **driven in parallel from `A_ref`** (not cascaded), each with C = 0.01 µF:

| Stage | Topology | Resistor | Phase of output vs. A_ref |
|---|---|---|---|
| Phase B | RC lag (series R, shunt C at the + input) | 551.3 kΩ | −120° |
| Phase C | CR lead (series C, shunt R at the + input) | 183.78 kΩ | +120° (≡ −240°) |

Values follow from

$$R_{lag} = \frac{\tan(\theta/2)}{2\pi f C} \qquad R_{lead} = \frac{1}{2\pi f C\,\tan(\theta/2)} \qquad (\theta = 120^\circ,\ f = 50\ \text{Hz})$$

<p align="center">
  <img src="images/fig_refgen_combined.png" alt="Oscillator and both phase shifters" width="90%">
  <br><img src="images/fig_reference_sinusoids.png" alt="Three reference sinusoids" width="90%">
</p>

### 3. Triangular carrier and PWM generation

- Carrier: PSpice `VPULSE` source configured as a **1 kHz, ±12 V triangular wave** (V1 = −12, V2 = 12, TR = TF = 0.5 ms, PW = 1 ns, PER = 1 ms) — 20× the fundamental, a common SPWM ratio.
- Each reference is compared against the carrier by a **pair of uA741 comparators**, giving six complementary gate signals: `PWMa/PWMaBar`, `PWMb/PWMbBar`, `PWMc/PWMcBar`. Small 0.184 V sources in the comparator supply network offset each pair so the complementary signals do not overlap (dead time against shoot-through).

<p align="center">
  <img src="images/fig_pwm_gen_3phase.png" alt="PWM comparator stage" width="90%">
  <br><img src="images/fig_pwm_waveform.png" alt="PWM gate waveform" width="90%">
</p>

### 4. Three-phase MOSFET bridge

Six **IRF140** N-channel MOSFETs form three half-bridge legs on a **20 V DC bus**. A **D1N3606** diode across each switch clamps the voltage spikes caused by inductor di/dt at turn-off. Before filtering, the output contains the 50 Hz fundamental plus harmonics clustered around the 1 kHz carrier.

<p align="center">
  <img src="images/fig_inverter_bridge.png" alt="Inverter bridge" width="55%">
  <img src="images/fig_inverter_output.png" alt="Unfiltered bridge output" width="90%">
</p>

### 5. LC output filter and load

Each phase has a series **L = 1 H** inductor and a shunt capacitor to a common (Y) node. Sizing for a 50 Hz corner:

$$f = \frac{1}{2\pi\sqrt{LC}} \;\Rightarrow\; C = 10.132\ \mu\text{F}$$

The load is three **1 kΩ resistors in a Y connection**.

<p align="center">
  <img src="images/fig_lc_filter_schematic.png" alt="LC filter and load" width="50%">
  <img src="images/fig_filter_output.png" alt="Filtered phase voltages" width="90%">
</p>

## Design Parameters at a Glance

| Block | Part / value |
|---|---|
| Op-amps (oscillator, shifters, comparators) | uA741, ±15 V supplies |
| Oscillator network | R₁ = R₂ = 1 kΩ, C₁ = C₂ = 3.1831 µF, R₃ = 2 kΩ, R₄ = 1 kΩ |
| Phase-shifter capacitor | 0.01 µF |
| Phase-shifter resistors | 551.3 kΩ (−120°), 183.78 kΩ (+120°) |
| Carrier | 1 kHz triangular, ±12 V |
| Power switches | IRF140 × 6 |
| Clamp diodes | D1N3606 × 6 |
| DC bus | 20 V |
| Filter | L = 1 H, C = 10.132 µF per phase (Y-connected capacitors) |
| Load | 3 × 1 kΩ, Y-connected |

## Simulation Results

**Line voltages** — balanced and phase-shifted:

<p align="center"><img src="images/fig_line_voltages.png" alt="Line-to-line voltages" width="90%"></p>

**Line currents** through the three load resistors:

<p align="center"><img src="images/fig_line_currents.png" alt="Line currents" width="90%"></p>

**Spectrum of V(A,B)** — one dominant 50 Hz line, negligible content elsewhere — and the PSpice Fourier result:

<p align="center">
  <img src="images/fig_freq_response.png" alt="Frequency response" width="90%">
  <br><img src="images/fig_thd_result.png" alt="THD result" width="30%">
</p>

**Phase differences** were computed from zero-crossing timestamps using

$$\Delta\varphi = \frac{\Delta t}{T}\times 360^\circ$$

giving 118.8° (V_AB→V_BC), 120.1° (V_BC→V_CA) and 121.1° (V_CA→V_AB). The 1–2° deviations are attributable to component tolerances in the RC phase-shifter networks and the finite resolution of the timing measurement.

## Getting Started

### Requirements

- **OrCAD PSpice 9.2** (Capture + PSpice A/D / Probe), or a compatible later release.
- Models used: `uA741` op-amp, `IRF140` MOSFET, `D1N3606` diode, `VPULSE` source (all from the standard PSpice libraries).

### Run the simulation

1. Open the project in OrCAD Capture and load the top-level schematic (the complete circuit shown above).
2. Create a **Transient** simulation profile running long enough to pass the oscillator's start-up transient and capture several steady-state cycles (the results here were read from roughly the 500–600 ms window; a total run of ~600 ms was used).
3. Run the simulation and use **Probe** to view the nets of interest:
   - `V(A_ref)`, `V(B_ref)`, `V(C_ref)` — reference sinusoids
   - `V(PWMa)`, `V(PWMaBar)` (and b, c) — gate signals
   - `V(A)`, `V(B)`, `V(C)` — filtered phase outputs
   - `V(A,B)`, `V(B,C)`, `V(C,A)` — line-to-line voltages
   - `I(R26)`, `I(R27)`, `I(R28)` — load currents

> The oscillator takes a short time to reach its steady amplitude. Measure after the start-up transient has died out.

## How the Results Were Measured

| Quantity | Method |
|---|---|
| Amplitude / peak values | Probe cursors on the steady-state window of `V(A,B)`, `V(B,C)`, `V(C,A)` and the load currents |
| Phase differences | Zero-crossing times of the line voltages, then Δφ = Δt/T × 360° |
| Spectrum | Probe FFT of `V(A,B)` |
| THD | PSpice **Fourier analysis**: centre frequency **50 Hz**, **10 harmonics**, output variable `V(A,B)` (reported 2.696573 %) |
| Power | Peak-current basis: 3 × Î² × R (see the note under [Key Results](#key-results)) |

## Repository Structure

> Adjust this to match the files actually committed to your repository.

```
.
├── README.md
├── schematic/              # PSpice / OrCAD Capture project and schematic files
├── report/                 # Final project report (Word / PDF)
├── presentation/           # Slides (PPTX / PDF)
└── images/                 # Schematics and waveforms used in this README
```

## Limitations

- **Simulation only.** No hardware prototype was built, so real component tolerances, parasitics and MOSFET switching losses are not captured.
- The oscillator and phase shifters are sensitive to resistor/capacitor tolerances; the 1–2° phase-spacing error seen in simulation would likely grow in hardware.
- The oscillator has a short **start-up transient** before its amplitude settles.
- **Low power** design (tens of milliwatts) — not suited to high-power use.
- Transformer-based voltage step-up is not included (poorly supported in PSpice).

## Future Work

- Build a breadboard/hardware prototype and compare against these simulations.
- Add closed-loop amplitude/frequency regulation to the oscillator to tighten phase accuracy and reduce drift.
- Scale to higher power, including transformer-based step-up evaluated in a magnetics-capable tool.
- Compare with a digital (microcontroller/FPGA) SPWM implementation.

## Team

| Name | Student ID |
|---|---|
| Sudipto Podder | 2306001 |
| Amir Hamza Asif | 2306002 |

**Course instructors:** Md. Ehsanul Karim (Lecturer), Md. Muktadir Hasan (Part-Time Lecturer)
Bangladesh University of Engineering and Technology (BUET), Department of Electrical and Electronic Engineering.

## References

1. IIT Roorkee Virtual Labs, *Three Phase SPWM Inverter — Theory*. <https://pe-iitr.vlabs.ac.in/exp/three-phase-spwm/theory.html>
2. R. F. Coughlin, *Operational Amplifiers and Linear Integrated Circuits*, 6th ed.
3. Texas Instruments, *uA741 Operational Amplifier* datasheet.
4. IRF140 power MOSFET and D1N3606 diode datasheets.
5. OrCAD PSpice 9.2 documentation; EEE 208 (S) course notes and lab materials, BUET.

## License

Released for academic and educational reference. Add a `LICENSE` file to specify the terms you want to apply to reuse.
