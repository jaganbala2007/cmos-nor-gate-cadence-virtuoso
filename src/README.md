# Transistor Netlist & SPICE Models (CMOS NOR)

This directory contains the Spectre transistor-level netlist representing the 2-input CMOS NOR gate cell designed in Cadence Virtuoso using the 90nm Generic Process Design Kit (`gpdk090`).

## Files Included

- **[`netlist.scs`](netlist.scs)**: Spectre SPICE netlist defining subcircuit `NOR_GATE`, port connectivity (`va`, `vb`, `vout`, `vdd`, `gnd`), device models (`gpdk090_pmos1v`, `gpdk090_nmos1v`), and testbench pulse stimuli.

## Netlist Architecture Summary

```
// PMOS Pull-Up (Series)
PM0: D=net19, G=va, S=vdd,   B=vdd (W=120nm, L=100nm)
PM1: D=vout,  G=vb, S=net19, B=vdd (W=120nm, L=100nm)

// NMOS Pull-Down (Parallel)
NM0: D=vout, G=va, S=gnd, B=gnd (W=120nm, L=100nm)
NM1: D=vout, G=vb, S=gnd, B=gnd (W=120nm, L=100nm)
```
