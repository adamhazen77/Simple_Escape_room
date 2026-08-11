# 🧩 Simple Escape Room - Multi-Level Security System

![License](https://img.shields.io/badge/License-MIT-green.svg)
![Platform](https://img.shields.io/badge/Simulation-Logicly_%7C_Tinkercad_%7C_Wokwi-blue.svg)
![Hardware](https://img.shields.io/badge/Hardware-74HC_Series_%7C_ESP32-orange.svg)

An end-to-end digital logic and embedded systems project simulating a 3-switch **Escape Room** security lock. The project demonstrates the evolution of a logic system across three distinct engineering phases: **Pure Logic Gates**, **Discrete Integrated Circuits (ICs)**, and a **Smart Microcontroller System (ESP32)**.

---

## 📌 Logic Architecture & Truth Table

The system evaluates three binary switch inputs ($S1, S2, S3$) to drive two output indicators:
* **Unlock:** Access granted when the correct combination is entered.
* **Alarm:** Security alert triggered upon entering an invalid/intruder combination.

### Boolean Logic Equations
* **Unlock Output:** $Unlock = S1 \cdot \overline{S2} \cdot S3$
* **Alarm Output:** $Alarm = S1 \cdot \overline{S2} \cdot \overline{S3}$

### Truth Table

| S3 | S2 | S1 | Unlock | Alarm | Condition / State |
| :-: | :-: | :-: | :----: | :---: | :--- |
| 0 | 0 | 0 | **0** | **0** | Idle |
| 0 | 0 | 1 | **0** | **1** | **Alarm Triggered** |
| 0 | 1 | 0 | **0** | **0** | Idle |
| 0 | 1 | 1 | **0** | **0** | Idle |
| 1 | 0 | 0 | **0** | **0** | Idle |
| 1 | 0 | 1 | **1** | **0** | **Access Unlocked** |
| 1 | 1 | 0 | **0** | **0** | Idle |
| 1 | 1 | 1 | **0** | **0** | Idle |

---

## 🛠 Project Implementations

### Phase 1: Pure Logic Gate Circuit (Logicly)
High-level architectural visualization created using AND and NOT logic gates to verify the core Boolean logic.

![Logic Circuit Diagram](Escape_room_Logic_Gates.png)

---

### Phase 2: Discrete IC Hardware Implementation (Tinkercad)
Real-world hardware implementation built on a breadboard using standard 74xx series logic ICs powered by a DC power supply.

![Tinkercad IC Circuit](Escape_room_TinkerCAD.txt)

#### Hardware Components (Tinkercad):
* **74HC04:** Hex Inverter (NOT Gates)
* **74HC11:** Triple 3-Input AND Gate
* **3x Slide Switches:** Representing $S1, S2, S3$
* **Status LEDs:** Green LED (Unlock) & Red LED (Alarm)
* **Current-Limiting Resistors & Power Supply**

---

### Phase 3: Smart Embedded System (Wokwi & ESP32)
Microcontroller-based implementation featuring real-time visual display and audio alerts.

![Wokwi ESP32 Circuit](Escape_room_Wokwi.txt)

#### System Components & Features (Wokwi):
* **ESP32 Microcontroller Dev Board**
* **16x2 I2C LCD Display:** Displays real-time system status (`LOCKED`, `UNLOCKED`, or `ALARM!`)
* **Status LEDs & Piezo Buzzer:** Visual indicators and sound frequency alerts during alarm mode
* **3x Input Switches:** Digital inputs read via GPIO pins

---

## 🔗 Live Interactive Simulations

* 🟢 **Wokwi ESP32 Simulation:** [Open Project on Wokwi](https://wokwi.com/projects/470202079105559553)
* 🟡 **Tinkercad IC Circuit:** [Open Project on Tinkercad](https://www.tinkercad.com/things/amJOGo156GL-31104012402196tinkercadtxt?sharecode=eEaoxxm2EWEMyiJyHCq2_WQHNbL8mdwfvUf7zGwi5Es)

---

## 📂 Repository Structure

```text
├── Escape_room_Logic_Gates.png   # High-level logic gate schematic
├── tinkercad_ic_circuit.png       # Tinkercad IC circuit breadboard view
├── wokwi_esp32_circuit.png        # Wokwi ESP32 circuit schematic
├── Escape_Room_Truth_table.csv    # Exported logic truth table data
└── README.md                      # Project documentation
