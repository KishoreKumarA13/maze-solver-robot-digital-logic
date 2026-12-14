# 🤖 Maze-Navigating Robot Using Pure Digital Logic (No Microcontroller)

**Project date:** April 2025  
**Course:** Digital System Design Laboratory (EI23402 / EI5402)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Hardware](https://img.shields.io/badge/Hardware-Pure%20Digital%20Logic-blue.svg)](#hardware-specifications)
[![Institution](https://img.shields.io/badge/MIT%20Campus-Anna%20University-crimson.svg)](https://www.annauniv.edu/)
[![Simulation](https://img.shields.io/badge/Simulation-Python%203-green.svg)](simulation/simulate_robot.py)

>> A two-sensor obstacle-avoidance robot controlled by combinational logic (7404 NOT gates and an L293D motor driver), with no microcontroller.

---

## 📌 Overview

This project demonstrates reactive obstacle avoidance using **two digital IR sensors**, a **7404 Hex Inverter IC**, and an **L293D dual H-Bridge motor driver**. The combinational logic maps front and right sensor readings directly to motor-driver inputs. It does not map or remember the maze, so it should be understood as a small obstacle-avoidance robot rather than a general maze-solving algorithm.

---

## 📸 Hardware Prototype & Circuit

<div align="center">
  <img src="media/hardware_setup.png" alt="Hardware Prototype Top View" width="550" />
  <p><em>Figure 1: Assembled Hardware Prototype with Dual IR Sensors and Breadboard Logic Circuit.</em></p>
</div>

<div align="center">
  <img src="hardware/circuit_diagram.png" alt="Circuit diagram showing front sensor F, right sensor R, their inverted outputs F' and R', and the motor-driver connections" width="650" />
  <p><em>Figure 2: Circuit wiring diagram (7404 inverter, L293D driver, and IR sensor connections).</em></p>
</div>

---

## 🧠 System Architecture & Block Diagram

```mermaid
graph LR
    subgraph SENSORS["Sensing Stage"]
        S1["Front IR Sensor (F)"]
        S2["Right IR Sensor (R)"]
    end

    subgraph LOGIC["Combinational Logic (7404 IC)"]
        NOT1["NOT Gate 1 (F')"]
        NOT2["NOT Gate 2 (R')"]
    end

    subgraph DRIVER["Actuation Driver (L293D)"]
        IN1["Rf = F' (IN1)"]
        IN2["Rb = F (IN2)"]
        IN3["Lf = R' (IN3)"]
        IN4["Lb = 0 (IN4, GND)"]
    end

    subgraph MOTORS["Differential Drive"]
        M1["Right DC Motor"]
        M2["Left DC Motor"]
    end

    S1 -->|F| NOT1
    S1 -->|F| IN2
    NOT1 -->|F'| IN1

    S2 -->|R| NOT2
    NOT2 -->|R'| IN3

    IN1 & IN2 --> M1
    IN3 & IN4 --> M2
```

---

## 🧮 Boolean Logic & Truth Table

### 1. Sensor Digital Definitions
- **$F$ (Front Sensor)**: `0` = Path clear ahead, `1` = Obstacle detected ahead.
- **$R$ (Right Sensor)**: `0` = Right side clear, `1` = Right wall / obstacle detected.

### 2. Output Logic Equations
- **Right Motor Forward ($R_f$)** = $\overline{F} = F'$
- **Right Motor Backward ($R_b$)** = $F$
- **Left Motor Forward ($L_f$)** = $\overline{R} = R'$
- **Left Motor Backward ($L_b$)** = $0$ *(Permanently grounded)*

### 3. Truth Table & Decision Matrix

| Front ($F$) | Right ($R$) | $F'$ | $R'$ | $R_f$ (Right Fwd) | $R_b$ (Right Rev) | $L_f$ (Left Fwd) | $L_b$ (Left Rev) | Robot Movement / Action |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---|
| **0** | **0** | `1` | `1` | **1** | **0** | **1** | **0** | 🟢 **Move Forward** (Corridor clear) |
| **0** | **1** | `1` | `0` | **1** | **0** | **0** | **0** | 🟡 **Slight Left Turn** (Steer away from right wall) |
| **1** | **0** | `0` | `1` | **0** | **1** | **1** | **0** | 🔵 **Turn Right** (Wall ahead, pivot into free right opening) |
| **1** | **1** | `0` | `0` | **0** | **1** | **0** | **0** | 🔴 **Right motor reverses; left motor stops** (robot turns right, assuming the motor orientations shown) |

The direction labels assume each motor's forward input moves its wheel forward. Confirm the physical turn direction on the assembled robot, since swapped motor leads or motor orientation can reverse it.

---

## Limitations & Future Work

- The controller has only front and right obstacle sensors; it cannot sense the full surroundings.
- It has no memory or map and does not detect visited locations, so it cannot guarantee finding an exit or handling loops.
- The truth table provides reactive obstacle avoidance, not a complete maze-solving algorithm.
- A future version could add more sensors and use a microcontroller with mapping or a flood-fill algorithm.


---

## 🛠️ Hardware Bill of Materials (BOM)

| S.No | Component | Quantity | Description / Specification |
|:---:|:---|:---:|:---|
| 1 | **IR Obstacle Sensor (Front)** | 1 | Active-low / active-digital optical proximity sensor |
| 2 | **IR Obstacle Sensor (Right)** | 1 | Digital infrared obstacle sensor with comparator |
| 3 | **7404 Hex Inverter IC** | 1 | 74LS04 / 74HC04 TTL/CMOS NOT gate IC (14-pin DIP) |
| 4 | **L293D Motor Driver IC** | 1 | Dual H-Bridge motor driver (16-pin DIP, 600mA/ch) |
| 5 | **BO DC Geared Motors** | 2 | 3-6V Dual shaft BO gear motors + rubber wheels |
| 6 | **2WD Robot Chassis** | 1 | Acrylic chassis kit with castor wheel & standoffs |
| 7 | **Power Supply** | 1 | 9V DC Battery / 7.4V Li-ion pack with 5V regulator |
| 8 | **Solderless Breadboard** | 1 | Half-size 400-point breadboard |
| 9 | **Jumper Wires** | As needed | Male-to-Male & Male-to-Female jumper wires |

For full pin connections and wiring schematics, see [docs/PIN_MAPPING.md](docs/PIN_MAPPING.md).

---

## 💻 Virtual Simulation & Testbench

A standalone Python testbench is included to verify the combinational truth table and step through a sample obstacle-response scenario.

### Running the Simulator:
```bash
# Run the automated truth table check and maze simulation
python simulation/simulate_robot.py

# Run interactive sensor input mode
python simulation/simulate_robot.py --interactive
```

---

## 📂 Repository Structure

```text
maze-solver-robot-digital-logic/
│
├── docs/                                  # Documentation and academic reports
│   ├── Maze_Solver_Robot_Report.pdf       # Full Project Mini-Project Report
│   └── PIN_MAPPING.md                     # Complete IC Pinout & Wiring Manual
│
├── hardware/                              # Circuit schematics
│   └── circuit_diagram.png                # Circuit diagram
│
├── media/                                 # Prototype photographs & media
│   └── hardware_setup.png                 # Real hardware setup photo
│
├── simulation/                            # Simulation & verification
│   └── simulate_robot.py                  # Python logic simulator & testbench
│
├── .gitignore                             # Git ignore configuration
├── CONTRIBUTING.md                         # Contribution guidelines
├── LICENSE                                # MIT License
└── README.md                              # Main documentation (this file)
```

---

## ⚡ Key Highlights & Advantages

- ⚡ **Fast logic response**: Gate propagation delay is approximately 10 ns; total robot response also depends on the sensors, driver, and motor mechanics.
- 📉 **No firmware to debug**: The control behavior is set by hardware logic, which still needs correct wiring and testing.
- 💡 **Educational Value**: A practical real-world demonstration of Boolean algebra and combinational digital logic design.
- 🔋 **Low Cost**: Built entirely using affordable, off-the-shelf discrete ICs.

---

## 👥 Authors & Academic Credits

This project was developed as part of the **Digital System Design Laboratory** course (**EI23402 / EI5402**):

* **Kishore Kumar A**
* **Dravid Anand D**

**Project Supervisor:**  
**Dr. C. Shanthi**, Professor,  
Department of Instrumentation Engineering,  
**Madras Institute of Technology (MIT) Campus, Anna University**, Chennai – 600 044.

📄 **Full Report:** [Download Project Report PDF](docs/Maze_Solver_Robot_Report.pdf)

---

## 📜 License

This project is licensed under the [MIT License](LICENSE) - feel free to use, modify, and build upon it for academic and non-commercial purposes.
