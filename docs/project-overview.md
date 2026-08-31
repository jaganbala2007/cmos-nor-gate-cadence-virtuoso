# Project Overview (CMOS NOR Standard Cell)

This repository documents the end-to-end custom IC physical design, circuit simulation, and sign-off verification of a 2-input CMOS NOR gate cell designed in **Cadence Virtuoso IC6.1** using **gpdk090** (90nm technology node).

## Key Accomplishments
- Full-custom schematic design with 2 series PMOS and 2 parallel NMOS.
- Pre-layout simulation in Spectre verifying complete truth table compliance over a 100ns transient window.
- Custom physical layout adhering to 90nm foundry rules in Virtuoso Layout Suite XL.
- **100% DRC Clean** (0 errors) and **100% LVS Match** (0 mismatches across devices, nets, pins, and parameters) using Cadence Assura.
