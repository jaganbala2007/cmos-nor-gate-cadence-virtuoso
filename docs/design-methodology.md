# Custom IC Design Methodology (CMOS NOR)

## Full-Custom Design Flow

The 2-input CMOS NOR gate design follows an industry-standard full-custom design hierarchy:

```
[Design Specifications: VDD=1.0V, gpdk090]
        |
        v
[Schematic Capture in Virtuoso Schematic Editor L]
        |
        v
[Symbol Generation: NOR standard cell]
        |
        v
[Testbench Entry: NOR_GATE_TEST_SIM]
        |
        v
[Spectre Engine Simulation & Log Capture in ADE L]
        |
        v
[Layout XL PhysConfig & Constraint Binding]
        |
        v
[Custom Mask Layout in Virtuoso Layout Suite XL]
        |
        v
[Assura DRC & LVS Sign-Off Verification (100% Match)]
```

## PDK & Cell Configuration
- **PDK**: Cadence Generic 90nm Process Design Kit (`gpdk090`)
- **Library**: `gates`
- **Cell**: `NOR_GATE`
- **Testbench**: `NOR_GATE_TEST_SIM`
