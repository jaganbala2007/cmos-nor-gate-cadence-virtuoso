# Custom Physical Layout (CMOS NOR)

This directory contains the physical mask layout created in Cadence Virtuoso Layout Suite XL using the 90nm Generic PDK (`gpdk090`).

## Layout Views

### 1. Schematic Constraint Manager & PhysConfig Binding
![PhysConfig Constraints](images/01_schematic_physconfig_constraints.png)

- Schematic Editor XL setup binding instance constraints and layout connectivity models.

---

### 2. Virtuoso Layout Suite XL (`gates NOR_GATE layout`)
![Virtuoso Layout XL](images/02_virtuoso_layout_xl.png)

### Layout Characteristics
- **Top Nwell**: 2 series PMOS transistors connected with active diffusion sharing (`net19`) and $N^+$ well tap tied to $V_{\text{DD}}$ rail.
- **Bottom P-Substrate**: 2 parallel NMOS transistors with shared drain diffusion connected to output `vout` and $P^+$ substrate tap tied to $\text{GND}$ rail.
- **Polysilicon Gates**: Continuous vertical poly strips forming gates for inputs `va` and `vb`.
