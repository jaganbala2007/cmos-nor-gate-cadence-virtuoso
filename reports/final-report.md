# Engineering Final Report: 2-Input CMOS NOR Standard Cell Design

**Author**: JAGADEESH B  
**Role**: VLSI / Custom IC Physical Design  
**Technology**: Cadence Virtuoso IC6.1 | Generic PDK 90nm (`gpdk090`) | Spectre  

---

## Executive Summary

This project presents the complete custom IC physical design, circuit simulation, layout mask generation, and verification of a 2-input CMOS NOR gate cell (`NOR_GATE`). Operating at a core supply voltage of $1.0\text{ V}$, the design features 2 series PMOS devices and 2 parallel NMOS devices, with full custom layout created in Virtuoso Layout Suite XL. The physical design achieved **100% DRC Cleanliness** and **100% LVS Schematic & Layout Match** with 0 mismatches across devices, nets, pins, and parameters.

---

## Verification & Sign-Off Summary

| Verification Step | Target / Tool | Status | Findings / Evidence |
|---|---|---|---|
| **Schematic Entry** | Virtuoso Schematic Editor L | `✓ PASSED` | 2 series PMOS (`net19`), 2 parallel NMOS |
| **PhysConfig Setup** | Schematic Editor XL Constraints | `✓ PASSED` | Connectivity bindings preserved |
| **Transient Simulation** | Cadence Spectre / ADE L | `✓ PASSED` | 323 accepted tran steps, full truth table |
| **Mask Layout** | Virtuoso Layout Suite XL | `✓ PASSED` | Compact cell pitch, Nwell/Psub taps |
| **Assura DRC** | Cadence Assura DRC | `✓ PASSED` | **0 DRC Errors Found** |
| **Assura LVS** | Cadence Assura LVS | `✓ PASSED` | **Schematic and Layout Match (0 Mismatches)** |

---

## Physical Design Sign-Off Highlights

1. **LVS Extraction**: Zero mal-formed devices, zero label shorts, zero label opens.
2. **LVS Comparison**: 0 Net mismatches, 0 Device mismatches, 0 Pin mismatches, 0 Parameter mismatches.
3. **DRC Compliance**: Zero design rule errors across all diffusion, poly, contact, and metal layers.
