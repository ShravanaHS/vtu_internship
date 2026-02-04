# Electrical Power Basics, Safe Wiring & Motor Drivers for Robotics
**Internship Learning Repository**

This module documents my internship learning on **electrical power fundamentals, safe wiring practices, grounding, and motor behavior**, with strong emphasis on **practical robotics and industrial automation scenarios (≈80%)**, supported by essential theory (≈20%).

---

## 1. Electrical Power Basics (Core Definitions)

### Direct Current (DC)
Direct Current (DC) flows in **one direction only**.  
Most robots, sensors, controllers, and motors operate using DC power.

---

### Current (I)
Current is the **flow of electric charge**, measured in Amperes (A).

- High current → more heat  
- Excess current → risk of burning components

---

### Voltage (V)
Voltage is the **electrical pressure** that pushes current through a circuit.

- Over-voltage can instantly damage electronics

---

### Power (P)
Power is the **rate of energy usage**, measured in Watts (W).
```
P = V × I
```

---

## 2. Why Power Basics Matter in Robotics

Robotic system failures often occur due to:
- Wrong voltage selection
- Excess current
- Incorrect power calculation
- Ignoring heat dissipation

**Goal:** Power robots **safely, efficiently, and reliably**.

---

## 3. DC Power in Robotics (Practical View)

### Where DC is Used
- Microcontrollers: 3.3V / 5V  
- Sensors: 3V–12V  
- DC motors: 6V / 12V / 24V  
- Servo motors

### Industry Example
An AGV (Automated Guided Vehicle) uses:
- 24V DC battery
- DC motors for motion
- Buck converter to generate 5V for MCU

➡ One battery, multiple safe voltages.

---

## 4. Current – The Hidden Killer

### Practical Scenario
DC Motor:
- Voltage: 12V
- Normal current: 2A

```
Power = 12 × 2 = 24W
```


### What Goes Wrong
- Motor stalls → current spikes to 5A
- Driver rated only for 2A
- Driver overheats and fails

**Lesson:**  
Always design using **maximum (stall) current**, not normal current.

---

## 5. Power Calculations (Critical Skill)

### Example 1: Motor Driver Selection
Motor:
- Voltage: 12V
- Max current: 3A

```
P = 12 × 3 = 36W
```


✔ Choose a driver rated **above 36W** (e.g., 50W).

---

### Example 2: Microcontroller Supply
MCU:
- Voltage: 5V
- Current: 300mA


```
P = 5 × 0.3 = 1.5W
```


✔ Use a regulator rated ≥ 2W.

---

## 6. Practical Safety Rules (Not Burning Parts)

1. **Never Over-Voltage**
   - 5V MCU on 12V → instant damage

2. **Current Draw ≠ Rated Current**
   - Always consider stall current for motors

3. **Heat = Power Loss**
   - High power → heat
   - Use heat sinks and airflow

4. **Use Protection**
   - Fuses
   - Current limiters
   - Correct wire thickness

---

## 7. Series vs Parallel & Safe Wiring

### Series Connection
- Same current through all components
- Voltage divides
- One failure stops entire circuit

### Parallel Connection
- Same voltage across all branches
- Current splits
- Other branches continue if one fails

---

### Practical Robotics Wiring Rules

#### Sensors
- Almost always wired **in parallel**
- Each sensor must receive rated voltage

#### Batteries
- Series → increases voltage  
- Parallel → increases capacity/runtime

#### LEDs
- LED + resistor in series for current limiting

#### Motors
- Do **not** wire motors in series
- Power motors in parallel using drivers

---

## 8. Ground Reference (Most Common Failure Cause)

Ground (GND) is the **0V reference point**.

**Key Rule:**  
Devices sharing signals **must share a common ground**.

### Common Symptoms Without Common Ground
- Random sensor readings
- MCU resets
- Communication failures (UART/I2C)

---

## 9. Common Wiring Mistakes (Intern-Level)

| Mistake | Result |
|------|------|
| Wrong voltage | Component burns |
| Underrated driver | Overheating |
| Thin wires | Voltage drop |
| No flyback diode | MCU reset / damage |
| No common ground | Noise & false readings |

---

## 10. Motors as Noisy Loads

### Why Motors Are Noisy
Motors are inductive and generate:
- Voltage spikes
- EMI (electromagnetic interference)
- Current surges

### Practical Impact
- PLC resets
- Sensor false triggers
- Power supply instability

---

## 11. Inrush Current

**Inrush current** is the high startup current drawn when a motor starts (5–10× rated current).

### Consequences
- Voltage dips
- Breaker trips
- Motor and PSU stress

### Industry Solution
- Soft starters
- VFDs
- Motor drivers with current control

---

## 12. Why Motor Drivers Exist (Key Concept)

A **motor driver**:
- Supplies high voltage & current
- Protects controller
- Controls speed & direction
- Reduces noise and inrush current

```
MCU → Motor Driver → Motor
```


Direct connection = controller damage.

---

## 13. Functions of Motor Drivers

- Current amplification
- Soft start (PWM ramping)
- Noise suppression
- Direction control (H-bridge)
- Protection (overcurrent, thermal, short-circuit)

---

## 14. Industry Use Cases

- **Industrial Automation:** VFDs, servo drives
- **Robotics & Drones:** ESCs, torque control
- **Automotive & EVs:** BLDC inverters
- **Consumer Appliances:** Washing machines, ACs
- **Renewable Energy:** Solar pump drives

---

## 15. Practical Internship Activities

- Measure inrush current using clamp meter
- Observe sensor noise near motors
- PWM speed control using motor driver
- EMI reduction using flyback diode

---

## 16. Internship Learning Outcomes

After this module, I can:
- Explain DC power fundamentals
- Calculate power and current safely
- Identify wiring mistakes
- Understand noisy loads and inrush current
- Justify the need for motor drivers
- Apply industry-standard wiring practices

---

## 17. Key Takeaways

- Voltage kills instantly  
- Current kills slowly  
- Power kills silently  

**Always calculate before connecting.**

---

📌 *This repository is created for academic documentation, internship evaluation, and robotics/automation learning.*

