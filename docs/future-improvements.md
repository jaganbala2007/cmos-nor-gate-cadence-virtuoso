# Future Improvements & Roadmap (CMOS NOR)

1. **Standard Cell Characterization**: Generate Liberty (`.lib`) timing and power lookup tables using Cadence Liberate.
2. **Post-Layout Parasitic Extraction (PEX)**: Run Quantus/Assura RC extraction to measure interconnect RC delays and compare pre-layout vs post-layout delay degradation.
3. **Corner Analysis (PVT)**: Execute Monte Carlo and Process-Voltage-Temperature (PVT) simulations across FF (Fast-Fast), SS (Slow-Slow), and TT (Typical-Typical) corners at $-40^\circ\text{C}$ and $125^\circ\text{C}$.
4. **Standard Cell Integration**: Combine Inverter, NAND, and NOR cells into an automated ASIC digital synthesis library (RTL to GDSII flow with Genus and Innovus).
