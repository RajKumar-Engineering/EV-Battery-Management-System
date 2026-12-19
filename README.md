# Electric Vehicle Battery Management System — V1

A MATLAB/Simulink portfolio project demonstrating battery monitoring, state-of-charge estimation, protection logic and simulated contactor control.

## System architecture

The model contains 11 functional subsystems and a monitoring dashboard, organized into 12 sections.

![System architecture](EV_BMS_Architecture.png)

## Battery specifications

| Parameter | Value |
|---|---:|
| Nominal pack voltage | 400 V |
| Capacity | 50 Ah |
| Nominal energy | 20 kWh |
| Internal resistance | 0.05 ohm |
| Initial SOC | 100% |
| Pack voltage limits | 300–480 V |
| Current magnitude limit | 100 A |
| Overtemperature threshold | 45 °C |
| Cell voltage limits | 3.0–4.2 V |

## Implemented functions

- Battery voltage, current, power and temperature monitoring
- Coulomb-counting SOC estimation with 0–100% saturation
- SOC-based remaining energy and capacity estimation
- Five-cell voltage monitoring and simplified balancing logic
- Pack and cell voltage protection, overcurrent and overtemperature detection
- Unified fault detection, fault retention and reset control
- Simulated contactor current cutoff
- Dashboard with four gauges and eight status lamps

## Normal-operation results

For a 3600-second simulation with a requested discharge current of −5 A applied at 10 seconds:

| Output | Reported result |
|---|---:|
| Terminal voltage | 399.75 V |
| SOC | 90.03% |
| Battery power | −1.999 kW |
| Temperature | 35 °C |
| Remaining energy | 18.01 kWh |
| Remaining capacity | 45.01 Ah |
| Latched fault | 0 |

## Validation

| Test | Scenario | Reported status |
|---|---|---|
| T01 | Charging / SOC upper saturation | Pass — upper limit only |
| T02 | Discharge | Pass |
| T03 | Overcurrent | Pass |
| T04 | Overtemperature | Pass |
| T05 | Pack undervoltage | Pass |
| T06 | Pack overvoltage | Pass |
| T07 | Cell overvoltage | Pass |
| T08 | Cell undervoltage | Pass |
| T09 | Fault retention | Pass |
| T10 | Reset and recovery | Pass |
| T11 | Reset during active fault | Pass |

The fault retention and reset tests used temporary fault injection at the latch. Results are based on recorded manual simulation checks before subsystem organization. The final exported model was reopened and checked under normal operation. These are not independent certification results.

- [Validation report](Documentation/EV_BMS_V1_Validation_Report.pdf)
- [Validation screenshots](Validation_Tests/)

## Running the model

1. Open `EV_BMS_simulink.slx` in MATLAB/Simulink or MATLAB Online.
2. Set Stop Time to 3600 seconds.
3. Run the simulation and inspect the dashboard and subsystem outputs.

## Scope and limitations

This educational model uses constant nominal voltage and resistance, idealized current gating, fixed temperature input and simplified cell balancing. The five monitored cells are illustrative and do not represent a complete 400 V pack configuration. Thresholds are illustrative, not validated manufacturer specifications. SOC saturation does not implement full-charge current cutoff. No hardware testing, production safety certification or ISO 26262 compliance is claimed.

## Planned V2 improvements

- Stateflow operating-state and fault management
- OCV–SOC lookup and first-order RC equivalent circuit model
- Automated validation and requirements traceability

