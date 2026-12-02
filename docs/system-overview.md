# System Overview

## Project Name
Electric Vehicle Using High Frequency Switching Circuit and Voltage Adjuster Circuit for Two Batteries

## Objective
To develop a dual-battery power management prototype that automatically switches between two battery sources and supports solar-assisted charging of the inactive battery.

## Working Principle
1. Two battery voltage levels are monitored by a microcontroller.
2. The voltage signals are measured using voltage divider circuits.
3. The controller compares the active battery voltage against a configured switching threshold.
4. MOSFET control signals are used to transfer the motor load to the backup battery.
5. The inactive battery receives solar-assisted charging through a PWM solar charge controller.
6. LEDs provide system status indications.

## System Components
- Arduino microcontroller
- Two lithium-ion batteries
- IRF540N power MOSFETs
- Flexible thin-film solar panel
- PWM solar charge controller
- Voltage divider circuit
- DC motor load
- LED indicators

## System Block Diagram

![System Block Diagram](system-block-diagram.png)

## System Flowchart

![System Flowchart](system-flowchart.png)


