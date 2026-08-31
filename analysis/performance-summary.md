# Electrical Performance & Waveform Analysis Summary (CMOS NOR)

## 1. Truth Table & Functional Verification

The transient simulation over $0 \text{ to } 100\text{ ns}$ confirms strict adherence to Boolean NOR logic ($Y = \overline{A + B}$):

| State | Input $v_a$ | Input $v_b$ | Expected $v_{out}$ | Simulated $v_{out}$ | Active Conduction Path |
|---|---|---|---|---|---|
| State 1 | Low ($0\text{ V}$) | Low ($0\text{ V}$) | High ($1.0\text{ V}$) | $1.000\text{ V}$ | PM0 ON, PM1 ON (Series PUN conducts to $V_{\text{DD}}$) |
| State 2 | High ($1.0\text{ V}$) | Low ($0\text{ V}$) | Low ($0\text{ V}$) | $0.000\text{ V}$ | NM0 ON (Parallel PDN pulls down to GND) |
| State 3 | Low ($0\text{ V}$) | High ($1.0\text{ V}$) | Low ($0\text{ V}$) | $0.000\text{ V}$ | NM1 ON (Parallel PDN pulls down to GND) |
| State 4 | High ($1.0\text{ V}$) | High ($1.0\text{ V}$) | Low ($0\text{ V}$) | $0.000\text{ V}$ | NM0 ON, NM1 ON (Dual parallel PDN paths) |

---

## 2. Spectre Transient Simulation Metrics

- **Total Accepted Transient Steps**: 323 steps
- **Simulation Time**: $0.0 \text{ to } 100\text{ ns}$
- **Integration Method**: `traponly` / `moderate`
- **Output Rail-to-Rail Swing**: $0.000\text{ V} \text{ to } 1.000\text{ V}$ (100% full swing, zero logic degradation)
- **Rise Transition ($t_r$)**: Governed by series PMOS $R_{\text{PUN}} \cdot C_L$ time constant.
- **Fall Transition ($t_f$)**: Governed by parallel NMOS $R_{\text{PDN}} \cdot C_L$ discharge rate.

---

## 3. Power Characteristics

- **Dynamic Power**:
  $$P_{dyn} = \alpha_{0 \to 1} \cdot C_L \cdot V_{DD}^2 \cdot f$$
  where NOR switching probability $\alpha_{0 \to 1} = \frac{1}{4} \cdot \frac{3}{4} = \frac{3}{16} = 0.1875$.
- **Static Leakage**: Low sub-threshold and gate tunneling leakage $(< 10\text{ nW})$ under 90nm standard $V_{th}$ models.
