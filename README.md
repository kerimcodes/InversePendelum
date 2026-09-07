# Rotary Inverted Pendulum Control

A real-time embedded control project for stabilizing a **rotary inverted pendulum** using encoder feedback, DC motor actuation, filtering, finite-state control, and cascade PD control.

The project was developed as a practical study of **feedback control, real-time embedded implementation, and the gap between theoretical models and physical systems**.

---

## 🚀 Project Overview

The objective is to swing the pendulum upward and stabilize it around the upright position while controlling the rotary arm.

The control system combines:

* Swing-up control
* Pendulum stabilization
* Cascade PD control
* Encoder feedback
* Signal filtering
* Finite State Machine (FSM)
* Actuator saturation and limiting
* Deadband compensation
* Safety constraints
* Fixed-rate control loop

The main control loop operates at approximately **100 Hz**.

---

## 🧩 System Architecture

```text
                ┌──────────────────┐
                │ Rotary Encoder   │
                └────────┬─────────┘
                         │
                         ▼
                Position / Velocity
                    Estimation
                         │
                         ▼
                ┌──────────────────┐
                │  State Machine   │
                └────────┬─────────┘
                         │
             ┌───────────┴───────────┐
             │                       │
             ▼                       ▼
         Swing-Up               Stabilization
                                     │
                                     ▼
                              Cascade Controller
                                     │
                                     ▼
                               PWM / Motor Cmd
                                     │
                                     ▼
                                   Motor
                                     │
                                     ▼
                              Rotary Pendulum
                                     │
                                     └─────── Feedback
```

---

## ⚙️ Control Strategy

The controller is organized into multiple operating states:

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

### Swing-Up

The swing-up phase injects energy into the pendulum until it approaches the upright region required for stabilization.

### Stabilization

Once the pendulum enters the capture region, the controller switches to feedback-based stabilization.

The stabilization stage uses a **cascade control structure**:

```text
Pendulum Angle Error
        │
        ▼
 Outer Controller
        │
        ▼
 Rotary Motion Reference
        │
        ▼
 Inner Controller
        │
        ▼
      Motor
```

This separates the pendulum stabilization problem from the rotary actuator response.

---

## 📡 Feedback and Signal Processing

The system uses encoder feedback to measure the mechanical states of the setup.

The implementation includes:

* Position measurement
* Angular velocity estimation
* Encoder signal processing
* Filtering
* Circular position handling
* Saturation and actuator constraints

Filtering is used to reduce measurement noise before the feedback signals are used by the controller.

---

## 🛡️ Safety and Actuator Handling

Real actuators are not ideal.

The implementation therefore includes:

* Motor command limiting
* PWM saturation
* Deadband compensation
* Mechanical position limits
* State-dependent safety handling
* Fixed-rate control execution

These mechanisms prevent the controller from treating the actuator as an unlimited ideal component.

---

## 🔬 Engineering Challenges

The physical prototype introduced several non-ideal effects that are difficult to reproduce in a purely theoretical model:

* Mechanical friction
* Cable-related constraints
* Limited continuous rotation
* Pendulum assembly imperfections
* Actuator deadband
* Mechanical disturbances
* Sensor noise

These effects directly influenced the controller behavior and required practical tuning and compensation.

This was one of the main objectives of the project:

> **To understand how a theoretically designed controller behaves when implemented on a real physical system.**

---

## 📊 Performance Evaluation

The system is evaluated using measured physical response rather than simulation-only results.

The main performance metrics are:

* Settling time
* Overshoot
* Steady-state error
* Stabilization quality
* Control effort
* Response to disturbances

Quantitative measurements can be added here as the experimental dataset is collected and analyzed.

---

## 🧠 What This Project Taught Me

This project helped connect control theory with embedded implementation.

Key topics explored:

* Feedback control
* Cascade control
* Encoder-based state measurement
* Sampling and control-loop timing
* Signal filtering
* Actuator saturation
* Deadband compensation
* Finite-state control
* Controller tuning
* Real-world nonlinear and mechanical effects

---

## 🔮 Future Improvements

Planned improvements include:

* System identification from experimental data
* Formal nonlinear/state-space modeling
* Quantitative controller comparison
* LQR-based stabilization
* Improved disturbance rejection
* More systematic parameter tuning
* Automated experiment logging and analysis

A future version will also compare the existing controller against state-space based approaches.

---

## 🛠️ Hardware & Software

### Hardware

* Arduino
* DC Motor
* BTS7960 Motor Driver
* Rotary Encoder
* Pendulum Encoder

### Software

* C/C++
* Arduino framework
* Embedded real-time control
* Encoder feedback
* Digital signal filtering

---

## 📁 Repository Structure

```text
.
├── .vscode/
├── PendelumSon2.ino
└── README.md
```

---

## 📌 Project Status

**Experimental / Active Development**

The system is functional as a physical control experiment and is being improved through controller tuning, modeling, and further analysis.

---

## 📚 Related Topics

`Control Systems` `Cascade Control` `Embedded Systems` `Feedback Control` `Arduino` `Real-Time Control` `Rotary Inverted Pendulum`
