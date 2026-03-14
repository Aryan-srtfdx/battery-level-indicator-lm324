# Battery Level Indicator using LM324

This project implements an analog battery level indicator for a lithium-ion battery using the LM324 operational amplifier configured as comparators. The circuit monitors battery voltage and displays the charge level using four LEDs representing 25%, 50%, 75%, and 100% battery levels.

The battery voltage range considered for this project is approximately **3.0V to 4.2V**, which corresponds to the typical operating range of a Li-ion battery.

---

## Circuit Diagram

![Battery Indicator Circuit](battery_indicator_circuit.png)

---

## Components Used

- LM324 Quad Operational Amplifier
- Zener Diode (≈5.1V reference)
- LEDs (4 × Red)
- Resistor network for voltage divider
- Current limiting resistors for LEDs
- Battery source (3.0V – 4.2V)
- Power supply (~9V)

Typical resistor values used in the design:

- R1 ≈ 1kΩ  
- R2, R3, R4 ≈ 330Ω  
- R5 ≈ 3.3kΩ  
- LED resistors ≈ 500Ω  

---

## Working Principle

A zener diode generates a stable reference voltage (~5.1V). A resistor divider network creates multiple threshold voltages which correspond to different battery charge levels.

These reference voltages are compared with the battery voltage using four LM324 comparators.

Each comparator controls one LED indicator. When the battery voltage exceeds a specific threshold, the corresponding LED turns ON.

---

## Battery Level Indication

| Battery Voltage | LED Indication | Charge Level |
|----------------|---------------|--------------|
| < 3.2 V | No LED | 0% (Critical) |
| > 3.2 V | D4 | 25% |
| > 3.5 V | D3 + D4 | 50% |
| > 3.8 V | D2 + D3 + D4 | 75% |
| > 4.1 V | D1 + D2 + D3 + D4 | 100% |

As the battery voltage increases, LEDs turn on sequentially to visually indicate the charge level.

---

## Simulation

The circuit was simulated using **LTspice** by sweeping the battery voltage from **3.4V to 4.2V** to observe LED switching behavior.

---

## Applications

- Battery monitoring systems  
- Portable electronics  
- Power management circuits  
- Battery charge indication systems

---

## Author

Aryan Kose  
