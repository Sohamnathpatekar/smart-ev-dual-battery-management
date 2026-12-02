# Arduino Pin Configuration

The project report documents the following connections:

| Arduino Pin | Function |
|---|---|
| A0 | Battery 1 voltage sensing |
| A1 | Battery 2 voltage sensing |
| D2 | MOSFET 1 control |
| D3 | MOSFET 2 control |
| D4 | Green LED |
| D5 | Yellow LED |
| D6 | Blue LED |
| D7 | Red LED |

## Voltage Divider

The report specifies:

- R1 = 20 kΩ
- R2 = 10 kΩ
- ADC reference = 5 V
- ADC resolution = 10 bit

Voltage conversion:

Vbattery = ADC reading × (5 / 1023) × (R1 + R2) / R2

Verify the physical circuit and safe input voltage before applying power.

Important: Confirm the exact microcontroller and MOSFET gate-driver design before using this pin configuration in hardware.
