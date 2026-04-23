# 🤖 Fuzzy Logic Controller (FLC) using Takagi-Sugeno (TS) Approach

## 📌 Overview

This project implements a **Fuzzy Logic Controller (FLC)** using the **Takagi-Sugeno (TS) fuzzy inference model**.
The system takes an input value (e.g., distance/error) and computes the **robot tilt angle** as output.

The TS approach uses **mathematical functions in the rule consequent**, and the final output is calculated using a **weighted average**.

---

## ⚙️ Features

* Implementation of **Low, Medium, High** membership functions
* TS fuzzy rule base with functional outputs
* Weighted average defuzzification
* Clean and readable Python code
* Demonstrates smooth control of robot tilt angle

---

## 🧠 Fuzzy System Design

### 🔹 Input

* Distance / Error (range: 0 to 10)

### 🔹 Output

* Robot Tilt Angle (in degrees)

---

## 🔺 Membership Functions

* **Low**
* **Medium**
* **High**

These are triangular membership functions defined over the input range.

---

## 📜 Rule Base (TS Model)

1. IF input is LOW → Tilt = 5 + 0.5x
2. IF input is MEDIUM → Tilt = 10 + x
3. IF input is HIGH → Tilt = 20 + 1.5x

---

## 🧮 Output Formula

Final output is computed using weighted average:

y = (w1*z1 + w2*z2 + w3*z3) / (w1 + w2 + w3)

Where:

* w = firing strength of each rule
* z = output of each rule

---

## 💻 Code Structure

* `low(x), medium(x), high(x)` → Membership functions
* `rule1(x), rule2(x), rule3(x)` → TS rule outputs
* `FLC_TS(x)` → Main fuzzy controller
* Main loop → Generates output

---

## ▶️ Sample Output

Input  ->  FLC Output  ->  Robot Tilt (degrees)

0   ->   5.00   ->   5.00 degrees
2   ->   7.00   ->   7.00 degrees
5   ->   15.00  ->   15.00 degrees
7   ->   24.50  ->   24.50 degrees
10  ->   35.00  ->   35.00 degrees

---

## 🚀 How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/your-username/flc-ts-controller.git
   ```

2. Navigate to the folder:

   ```bash
   cd flc-ts-controller
   ```

3. Run the Python file:

   ```bash
   python flc_ts.py
   ```

---

## 📚 Applications

* Robotics control systems
* Intelligent decision-making
* Adaptive systems
* Automation

---

## 👩‍💻 Author

Hemdatta Das
M.E. (CSE), University of Burdwan

---

## ⭐ Notes

This project is useful for:

* Academic assignments
* Understanding fuzzy logic
* Interview and viva preparation

---

## 📌 Future Improvements

* Add graphical visualization
* Implement in MATLAB / Simulink
* Extend to multi-input systems

---
## 📊 Diagrams

### 🔹 Block Diagram
![Block Diagram](images/block_diagram.png)

### 🔹 Membership Functions
![Membership Functions](images/membership_functions.png)

### 🔹 TS Rules
![TS Rules](images/rules.png)

### 🔹 Robot Tilt Concept
![Robot Tilt](images/robot_tilt.png)

### 🔹 Sample Output
![Output](images/output.png)
