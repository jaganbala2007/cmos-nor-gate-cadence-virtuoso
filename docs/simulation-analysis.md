# Spectre Simulation & Waveform Analysis (CMOS NOR)

## ADE L Simulation Configuration

- **Simulator**: Cadence Spectre
- **Analysis**: Transient Analysis (`tran`)
- **Stop Time**: $100\text{ ns}$
- **Accuracy Preset**: `moderate`
- **Spectre Statistics**: 323 accepted transient time steps, CPU time 304.9 ms.
- **Signals Plotted**:
  - `va`: Input pulse (Period = $40\text{ ns}$)
  - `vb`: Input pulse (Period = $20\text{ ns}$)
  - `vout`: Output transient response

## Boolean Verification

1. When $v_a = 0\text{ V}, v_b = 0\text{ V}$: Both PMOS transistors (`PM0`, `PM1`) are strongly ON, pull-down NMOS are OFF. Output is pulled to $1.0\text{ V}$.
2. When $v_a = 1\text{ V}, v_b = 0\text{ V}$: `PM0` is OFF, `NM0` is ON. Output is pulled down to $0.0\text{ V}$.
3. When $v_a = 0\text{ V}, v_b = 1\text{ V}$: `PM1` is OFF, `NM1` is ON. Output is pulled down to $0.0\text{ V}$.
4. When $v_a = 1\text{ V}, v_b = 1\text{ V}$: Both PMOS are OFF, both NMOS (`NM0`, `NM1`) conduct. Output is pulled down to $0.0\text{ V}$.
