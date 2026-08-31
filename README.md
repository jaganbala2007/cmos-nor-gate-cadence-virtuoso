# CMOS NOR Gate Design, Layout & Physical Verification using Cadence Virtuoso

![VLSI Design](https://img.shields.io/badge/VLSI-ASIC%20Design-blue)
![Cadence Virtuoso](https://img.shields.io/badge/EDA-Cadence%20Virtuoso%20IC6.1-red)
![Spectre Simulator](https://img.shields.io/badge/Simulation-Spectre-green)
![Assura Verification](https://img.shields.io/badge/Verification-Assura%20DRC%20%2F%20LVS-orange)
![Technology](https://img.shields.io/badge/PDK-gpdk090%20(90nm)-purple)
![License](https://img.shields.io/badge/License-MIT-brightgreen)
![Status](https://img.shields.io/badge/Project%20Status-✓%20COMPLETED-success)

An end-to-end custom IC design, transistor-level simulation, physical mask layout, and verification flow for a **2-Input CMOS NOR Gate** implemented in **Cadence Virtuoso** using the **90nm Generic Process Design Kit (gpdk090)**.

---

## Table of Contents
1. [Project Overview](#project-overview)
2. [Engineering Specifications & Circuit Architecture](#engineering-specifications--circuit-architecture)
3. [VLSI Custom IC Design Flow](#vlsi-custom-ic-design-flow)
4. [Tools & Technologies](#tools--technologies)
5. [Schematic Capture & Sizing](#schematic-capture--sizing)
6. [Testbench & Spectre Simulation](#testbench--spectre-simulation)
7. [Physical Layout Design in Virtuoso Layout Suite XL](#physical-layout-design-in-virtuoso-layout-suite-xl)
8. [Physical Verification (Assura DRC & LVS 100% Match)](#physical-verification-assura-drc--lvs-100-match)
9. [Cadence Virtuoso Reproduction Guide](#cadence-virtuoso-reproduction-guide)
10. [Recruiter Skill & Competency Matrix](#recruiter-skill--competency-matrix)

---

## Project Overview

This repository presents a comprehensive full-custom ASIC standard-cell implementation of a 2-input CMOS NOR gate (`NOR_GATE`). In CMOS technology, NOR gates require series-connected PMOS devices in the Pull-Up Network (PUN) and parallel-connected NMOS devices in the Pull-Down Network (PDN).

Key deliverables documented in this repository:
- Transistor schematic capture and symbol generation in **Cadence Virtuoso Schematic Editor L**.
- Transient pre-layout SPICE simulation across a $100\text{ ns}$ window (323 accepted transient time steps) using the **Cadence Spectre Simulator**.
- Custom physical layout adhering to 90nm design rules in **Virtuoso Layout Suite XL**.
- Sign-off physical verification with **Cadence Assura DRC (0 errors clean)** and **Assura LVS (100% Schematic & Layout Match)**.

---

## Engineering Specifications & Circuit Architecture

```
         VDD (1.0 V)
              |
          +---+---+
          |  PM0  |         <-- Pull-Up Network (Series PMOS)
va -------|o      |
          +---+---+
              | net19
          +---+---+
          |  PM1  |
vb -------|o      |
          +---+---+
              |
              +---+---+---------> vout
          |       |
      +---+---+ +-+-----+
      |  NM0  | |  NM1  |   <-- Pull-Down Network (Parallel NMOS)
va ---|       | |       |--- vb
      +---+---+ +-+-----+
          |       |
          +---+---+
              |
          GND (0 V)
```

### Boolean Function & Truth Table
$$v_{out} = \overline{v_a + v_b}$$

| State | Input $v_a$ | Input $v_b$ | Output $v_{out}$ | Active Conduction Path |
|---|---|---|---|---|
| 1 | $0\text{ V}$ (Low) | $0\text{ V}$ (Low) | $1.0\text{ V}$ (High) | `PM0` (ON), `PM1` (ON) - Series PUN Conduction |
| 2 | $1.0\text{ V}$ (High) | $0\text{ V}$ (Low) | $0.0\text{ V}$ (Low) | `NM0` (ON) - Parallel PDN Pull-Down |
| 3 | $0\text{ V}$ (Low) | $1.0\text{ V}$ (High) | $0.0\text{ V}$ (Low) | `NM1` (ON) - Parallel PDN Pull-Down |
| 4 | $1.0\text{ V}$ (High) | $1.0\text{ V}$ (High) | $0.0\text{ V}$ (Low) | `NM0` (ON), `NM1` (ON) - Dual PDN Conduction |

---

## VLSI Custom IC Design Flow

```mermaid
flowchart TD
    A[Design Specs & 90nm PDK Setup\ngpdk090 / VDD = 1.0V] --> B[Schematic Entry\nVirtuoso Schematic Editor L]
    B --> C[Symbol Creation\nNOR Standard Symbol]
    C --> D[Testbench Setup\nNOR_GATE_TEST_SIM]
    D --> E[Spectre Simulation\nADE L Transient Analysis 0-100ns]
    E --> F[Waveform & Timing Verification\nVirtuoso Visualization & Analysis XL]
    F --> G[Layout XL Initialization\nPhysConfig & Constraint Binding]
    G --> H[Physical Mask Layout\nVirtuoso Layout Suite XL]
    H --> I[Assura DRC Verification\n0 DRC Errors Clean]
    I --> J[Assura LVS Verification\n100% Schematic & Layout Match]
    J --> K[Sign-Off Documentation & Git Delivery]
```

---

## Tools & Technologies

| Tool / Technology | Category | Status | Role in Design Pipeline |
|---|---|---|---|
| **Cadence Virtuoso IC6.1** | Custom IC Framework | `✓ COMPLETED` | EDA System Infrastructure |
| **Virtuoso Schematic Editor L/XL** | Circuit Design | `✓ COMPLETED` | Transistor capture, testbench, PhysConfig |
| **Cadence Spectre Simulator** | Simulation Engine | `✓ COMPLETED` | SPICE transient analysis (323 steps) |
| **ADE L Environment** | Simulation Manager | `✓ COMPLETED` | Transient setup, output net probes |
| **Virtuoso Visualization XL** | Waveform Viewer | `✓ COMPLETED` | Signal integrity & rail-to-rail analysis |
| **Virtuoso Layout Suite XL** | Physical Mask Design | `✓ COMPLETED` | Custom cell layout, well tap placement |
| **Cadence Assura DRC** | Physical Verification | `✓ COMPLETED` | Geometry & design rule sign-off (0 errors) |
| **Cadence Assura LVS** | Physical Verification | `✓ COMPLETED` | Device, net, and pin matching (0 mismatches) |
| **90nm Generic PDK (`gpdk090`)** | Technology Node | `✓ COMPLETED` | 1.0V core transistor models & tech files |

---

## Schematic Capture & Sizing

### 1. Transistor Schematic (`gates NOR_GATE schematic`)
![CMOS NOR Schematic](schematic/images/01_nor_schematic.png)

- **Series PMOS Transistors (`PM0`, `PM1`)**: Model `gpdk090_pmos1v`, $W = 120\text{ nm}, L = 100\text{ nm}, m = 1$. Connected in series between `vdd` and `vout` via intermediate node `net19`.
- **Parallel NMOS Transistors (`NM0`, `NM1`)**: Model `gpdk090_nmos1v`, $W = 120\text{ nm}, L = 100\text{ nm}, m = 1$. Connected in parallel between `vout` and `gnd`.
- **I/O Pins**: `va` (input), `vb` (input), `vout` (output), `vdd` (power), `gnd` (ground).

---

## Testbench & Spectre Simulation

### 1. Testbench Circuit (`gates NOR_GATE_TEST_SIM schematic`)
![CMOS NOR Testbench](schematic/images/02_nor_testbench.png)

- **DC Supply ($V_2$)**: $1.0\text{ V}$ tied to `vdd`.
- **Stimulus Pulse $V_0$ (`va`)**: $v_1 = 0\text{ V}, v_2 = 1.0\text{ V}, t_r = 50\text{ ps}, \text{Period} = 40\text{ ns}$.
- **Stimulus Pulse $V_1$ (`vb`)**: $v_1 = 0\text{ V}, v_2 = 1.0\text{ V}, t_r = 50\text{ ps}, \text{Period} = 20\text{ ns}$.

### 2. ADE L & Spectre Log
![ADE L Simulation Setup](simulation/waveforms/01_ade_l_simulation_setup.png)
![Spectre Simulation Log](simulation/waveforms/02_spectre_simulation_log.png)

- **Transient Duration**: $0 \text{ to } 100\text{ ns}$
- **Accepted Time Steps**: 323 steps
- **Simulation Convergence**: Zero convergence errors reported by Spectre engine.

### 3. Transient Response Waveforms
![Transient Waveforms](simulation/waveforms/03_transient_response_waveform.png)

- Full rail-to-rail swing ($0.0\text{ V} \text{ to } 1.0\text{ V}$). Validates output is HIGH ($1.0\text{ V}$) only when both inputs `/va` and `/vb` are simultaneously LOW ($0\text{ V}$).

---

## Physical Layout Design in Virtuoso Layout Suite XL

### 1. Constraint Manager & PhysConfig Setup
![PhysConfig Constraints](layout/images/01_schematic_physconfig_constraints.png)

### 2. Custom Layout (`gates NOR_GATE layout`)
![Virtuoso Layout XL](layout/images/02_virtuoso_layout_xl.png)

- **Layout Highlights**:
  - **Series PMOS Topology**: Implemented with shared active diffusion (`net19`) to minimize parasitic capacitance and contact resistance.
  - **Parallel NMOS Topology**: Shared drain diffusion routing directly to output Metal1.
  - **Substrate Reliability**: Dedicated $N^+$ well tap connected to $V_{\text{DD}}$ and $P^+$ substrate tap connected to $\text{GND}$ to prevent latch-up.

---

## Physical Verification (Assura DRC & LVS 100% Match)

### 1. Assura DRC Sign-Off (0 Errors)
![Assura DRC Clean](verification/drc/images/01_assura_drc_clean.png)

- **Result**: **`No DRC errors found.`** Fully compliant with `gpdk090` geometric design rules.

### 2. Assura LVS Sign-Off (100% Match)
![Assura LVS Match Report](verification/lvs/images/01_assura_lvs_match_report.png)
![Assura LVS Debug Confirmation](verification/lvs/images/02_assura_lvs_debug_dialog.png)

- **Extraction Information**:
  - 0 mal-formed devices, 0 label short problems, 0 label open problems.
- **Comparison Information**:
  - **0 Net Mismatches**
  - **0 Device Mismatches**
  - **0 Pin Mismatches**
  - **0 Parameter Mismatches**
- **Sign-Off Status**: **`*** Schematic and Layout Match ***`**

---

## Cadence Virtuoso Reproduction Guide

To reproduce this project in Cadence Virtuoso:

1. **Library Setup**:
   ```bash
   virtuoso &
   ```
   Open Library Manager (`Tools -> Library Manager`). Create library `gates` and attach technology library `gpdk090`.

2. **Schematic Creation**:
   - Create cell `NOR_GATE` with view `schematic`.
   - Add PMOS (`gpdk090_pmos1v`) in series and NMOS (`gpdk090_nmos1v`) in parallel ($W=120\text{nm}, L=100\text{nm}$).
   - Add pins: `va` (input), `vb` (input), `vout` (output), `vdd` (input), `gnd` (input).
   - Check and Save (`Shift + X`).

3. **Symbol Creation**:
   - `Create -> Cellview -> From Cellview`. Generate symbol `NOR`.

4. **Simulation**:
   - Create testbench cell `NOR_GATE_TEST_SIM`.
   - Launch ADE L (`Launch -> ADE L`).
   - Set analysis to `tran` with stop time `100n`.
   - Select outputs `/va`, `/vb`, `/vout` to plot.
   - Run simulation (`Simulation -> Netlist and Run`).

5. **Layout Generation & Verification**:
   - In Schematic Editor, select `Launch -> Layout XL`.
   - Generate all components from source (`Connectivity -> Generate -> All From Source`).
   - Place PMOS in Nwell and NMOS in Psub. Route poly gates and Metal1 interconnects.
   - Run Assura DRC (`Assura -> Run DRC`). Verify `No DRC errors found`.
   - Run Assura LVS (`Assura -> Run LVS`). Verify `Schematic and Layout Match`.

---

## Recruiter Skill & Competency Matrix

| Skill / Domain | Industry Application | Demonstrated in this Project |
|---|---|---|
| **Transistor-Level IC Design** | Custom IC / Standard Cell Design | Series PMOS / parallel NMOS sizing, pull-up/pull-down optimization |
| **SPICE Simulation & Modeling** | Analog / Digital Circuit Characterization | Spectre transient analysis (323 steps), pulse stimuli setup, timing validation |
| **Custom Mask Layout (EDA)** | Physical Layout Engineering | Virtuoso Layout Suite XL, PhysConfig constraint setup, tap placement |
| **Physical Verification** | Sign-Off DRC / LVS Engineering | Assura DRC clean sign-off (0 errors), 100% LVS match (0 mismatches) |
| **ASIC / Standard Cell Flow** | Silicon Engineering & Library Dev | Diffusion sharing, latch-up prevention, rail-to-rail swing |

---

## Author & Contact

- **Author**: JAGADEESH B
- **Portfolio**: Custom IC Design & VLSI Engineering
- **GitHub**: [@jaganbala2007](https://github.com/jaganbala2007)
- **Repository**: [cmos-nor-gate-cadence-virtuoso](https://github.com/jaganbala2007/cmos-nor-gate-cadence-virtuoso)

---

*This project is distributed under the MIT License. See [LICENSE](LICENSE) for details.*
