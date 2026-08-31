# Physical Layout Design Methodology (CMOS NOR)

## Layout Structure in Virtuoso Layout Suite XL

The physical implementation of the CMOS NOR gate is structured to optimize standard cell pitch, minimize interconnect parasitics, and guarantee latch-up immunity.

### 1. Well & Substrate Planning
- **Nwell**: Contains the 2 series PMOS transistors (`PM0` and `PM1`) alongside a dedicated $N^+$ well tap connected to the top $V_{\text{DD}}$ rail.
- **P-Substrate**: Contains the 2 parallel NMOS transistors (`NM0` and `NM1`) alongside a dedicated $P^+$ substrate tap connected to the bottom $\text{GND}$ rail.

### 2. Symmetrical Interconnect Routing
- **Series PMOS Interconnect (`net19`)**: Achieved through direct active diffusion sharing between PM0 and PM1 channels, avoiding unnecessary contact resistance and parasitic metal capacitance.
- **Parallel NMOS Drains**: Metal1 layer shorts both NMOS drains together and connects directly to output pin `vout`.
- **Power & Ground Rails**: Continuous horizontal Metal1 rails with standard cell boundary alignment for standard cell abutting.
