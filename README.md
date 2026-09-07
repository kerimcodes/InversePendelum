# Rotary Inverted Pendulum Control

A real-time embedded control project for stabilizing a rotary inverted pendulum using encoder feedback, DC motor actuation, filtering, and cascade control.

The project was developed as a practical study of feedback control, embedded implementation, and the challenges of transferring control theory to a real physical system.

---

## 🚀 Project Overview

The objective is to swing the pendulum upward and stabilize it around the upright position while controlling the rotary arm.

The control architecture combines:

* Swing-up control
* Pendulum stabilization
* Cascade control
* Encoder feedback
* Signal filtering
* Finite State Machine (FSM)
* Motor command limiting
* Deadband compensation

The main control loop operates at approximately **100 Hz**.

---

## 🧩 System Architecture

```text
          Rotary Encoder
                │
                ▼
          Position Feedback
                │
                ▼
        ┌───────────────┐
        │ Control Logic │
        └───────────────┘
                │
        ┌───────┴────────┐
        │                │
        ▼                ▼
    Swing-Up         Stabilization
                         │
                         ▼
                  Cascade Controller
                         │
                         ▼
                     Motor PWM
                         │
                         ▼
                       Motor
                         │
                         ▼
                 Rotary Pendulum
                         │
                         └───────────────┐
                                         ▼
                                   Encoder Feedback
```

---

## ⚙️ Main Components

### Feedback

* Dual encoder feedback
* Encoder signal processing
* Filtering
* Position and angular measurements

### Control

* Swing-up controller
* Stabilization controller
* Cascade PD control
* Deadband compensation
* Output saturation / motor limits

### Software

* Finite State Machine
* Fixed-rate control loop
* Safety checks
* Actuator command limiting

---

## 🔬 Control Strategy

The system is divided into multiple operating states:

```text
IDLE
  ↓
SWING-UP
  ↓
CATCH
  ↓
STABILIZATION
  ↓
SAFE / LIMIT STATE
```

Once the pendulum approaches the upright region, the control logic transitions from swing-up to stabilization.

The stabilization stage uses a cascade control structure to regulate the system response.

---

## 📊 Performance

The system was evaluated using the measured response of the physical setup.

Important performance characteristics include:

* Settling time
* Overshoot
* Stabilization behavior
* Control effort
* Response to disturbances

The physical prototype introduced non-ideal effects that influenced the final response, including mechanical constraints and imperfections in the pendulum assembly.

---

## ⚠️ Engineering Challenges

Unlike an ideal simulation, the physical system contained mechanical limitations.

Examples included:

* Cable-related mechanical constraints
* Limited continuous rotation
* Imperfections in the pendulum rod
* Mechanical disturbances
* Actuator deadband

These effects resulted in additional overshoot and settling-time degradation compared with the idealized model.

Rather than treating these effects purely as software problems, they were incorporated into the control implementation through filtering, deadband compensation, output limits, and controller adjustments.

---

## 🧠 What I Learned

This project helped me connect theoretical control concepts with real hardware:

* Feedback control
* Cascade control
* Encoder-based measurement
* Sampling and control-loop timing
* Filtering
* Actuator limitations
* State-machine design
* Controller tuning
* Real-world system non-idealities

---

## 🔮 Future Improvements

Potential improvements include:

* More accurate system identification
* Formal state-space modeling
* LQR-based stabilization
* Improved mechanical design
* Quantitative comparison of PID/PD, cascade, and state-space controllers
* More detailed experimental performance analysis

---

## 🛠️ Technologies

* C/C++
* Arduino
* DC Motor
* Encoder
* BTS7960
* Feedback Control
* Cascade Control
* Embedded Systems
