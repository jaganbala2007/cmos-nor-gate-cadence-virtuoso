# Transistor Sizing & Physical Design Optimization (CMOS NOR)

## 1. Sizing Methodology & Series PMOS Penalty

In a 2-input NOR gate ($Y = \overline{A + B}$):
- **PUN (Pull-Up Network)**: Two PMOS transistors (`PM0` and `PM1`) are connected in **series**.
- **PDN (Pull-Down Network)**: Two NMOS transistors (`NM0` and `NM1`) are connected in **parallel**.

### Series PMOS Mobility Penalty
Because hole mobility is lower than electron mobility ($\mu_p \approx \mu_n / 2.5$), connecting two PMOS transistors in series significantly increases the pull-up channel resistance:
$$R_{\text{PUN}} = R_{p1} + R_{p2} = 2 R_p$$

To match the pull-down resistance of a unit inverter ($R_n$), the theoretical PMOS width in a 2-input NOR must be:
$$W_p \approx 2 \times 2.5 \times W_n = 5 \cdot W_n$$

### Trade-Offs in Practical Sizing
- **Area & Input Capacitance Penalty**: Sizing PMOS to $5\times$ increases gate input capacitance ($C_g = C_{ox} W L$) dramatically, which slows down the driving stage.
- **gpdk090 Implementation**: In standard balanced cells, PMOS width is chosen at $W = 120\text{ nm}, L = 100\text{ nm}$ to prioritize low input capacitance and compact cell area, while maintaining full noise margins.

---

## 2. Dual Euler Graph & Layout Optimization

1. **PUN Graph**: Series vertices across `vdd`, intermediate node `net19`, and `vout` ordered by input sequence $(A, B)$.
2. **PDN Graph**: Parallel edges between `vout` and `gnd` sharing active drain/source diffusions.
3. **Eulerian Traversal**: The shared sequence $(A, B)$ enables aligned vertical polysilicon gate routing across PMOS and NMOS channels without crossing wires or diffusion breaks.
