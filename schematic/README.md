# Schematic Design & Testbench Setup (CMOS NOR)

This directory contains the transistor schematic captures and testbench circuits for the 2-input CMOS NOR gate cell designed in Cadence Virtuoso.

## Schematics

### 1. Transistor Schematic (`gates NOR_GATE schematic`)
![CMOS NOR Schematic](images/01_nor_schematic.png)

- **PMOS Transistors (`PM0`, `PM1`)**: Model `gpdk090_pmos1v`, $W = 120\text{ nm}, L = 100\text{ nm}, m = 1$, connected in series between `vdd` and `vout` via intermediate node `net19`.
- **NMOS Transistors (`NM0`, `NM1`)**: Model `gpdk090_nmos1v`, $W = 120\text{ nm}, L = 100\text{ nm}, m = 1$, connected in parallel between `vout` and `gnd`.
- **I/O Pins**: `va` (input), `vb` (input), `vout` (output), `vdd` (power), `gnd` (ground).

---

### 2. Testbench Simulation Setup (`gates NOR_GATE_TEST_SIM schematic`)
![CMOS NOR Testbench](images/02_nor_testbench.png)

- **DC Power Supply ($V_2$)**: $V_{\text{DC}} = 1.0\text{ V}$.
- **Input Pulse $V_0$ (`va`)**: $V_1 = 0\text{ V}, V_2 = 1.0\text{ V}, t_r = 50\text{ ps}, \text{Period} = 40\text{ ns}$.
- **Input Pulse $V_1$ (`vb`)**: $V_1 = 0\text{ V}, V_2 = 1.0\text{ V}, t_r = 50\text{ ps}, \text{Period} = 20\text{ ns}$.
- **Instance**: Instantiates IEEE standard `NOR` symbol (`gates NOR_GATE`).
