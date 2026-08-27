# Rotary Inverted Pendulum (Furuta Pendulum) Control System

## Project Overview
This repository contains the embedded control software developed for balancing and stabilizing a custom-built Rotary Inverted Pendulum (Furuta Pendulum). Operating on a 100 Hz control loop, the system aims to swing up the pendulum from a stationary, downward-hanging position to its upright apex and actively maintain this unstable equilibrium point.

## Hardware Architecture
*   **Microcontroller:** Arduino
*   **Motor & Driver:** DC Motor and BTS7960 Motor Driver (RPWM/LPWM configuration)
*   **Sensors:** Dual Optical Encoders 
    *   Pendulum Encoder: 1200 Pulses/Revolution (2X Resolution)
    *   Motor Encoder: 200 Pulses/Revolution (2X Resolution)
*   **Physical Constraints:** Due to the mechanical fragility of the pendulum structure, sudden torque variations and hardware limit collisions are constrained via software. Optimized acceleration profiles are preferred over aggressive maneuvers to protect the physical setup.

## Control Algorithms and Software Architecture
A 4-state Finite State Machine (FSM) is designed to manage the system's behavior across different dynamic regions:

*   **SWING_UP:** Energy is pumped into the system by applying forward/backward thrust to the motor based on the direction of the pendulum's velocity (Kickstart). To prevent power loss while the pendulum climbs, the standard cosine multiplier was removed from the equation, and motor power is safely capped at 60%.
*   **CATCHING:** Engages when the pendulum approaches the apex within ±90 degrees (300 pulses). It tracks the trajectory to reach the target pendulum velocity and applies active braking (`K_fren`) based on the squared velocity difference to prevent the pendulum from overshooting the apex.
*   **BUFFER ZONE & BALANCING:** A **Cascade PD Control** architecture that activates when the system is very close to the apex (±90 pulses).
    *   **Outer Loop:** Aims to keep the motor at the center position (0 radians).
    *   **Inner Loop:** Uses the error deviation from the outer loop to maintain the instantaneous balance of the pendulum at the apex.
    *   **Deadband Compensation:** A continuous minimum PWM value (`min_pwm = 10`) is added to the calculated output voltage to overcome the motor's static friction and ensure smooth actuation.

## Signal Processing and Data Filtering
*   **2X Resolution:** `CHANGE` interrupts are used instead of `RISING` to double the reading precision of the encoder data.
*   **Circular EMA Filter:** An Exponential Moving Average (EMA) filter (80% new reading, 20% historical data) is applied to mitigate noise from sensor readings. Since the pendulum can rotate continuously, the filtering is made compatible with circular (modulo) calculations using the `fmod` function to prevent phase jumps.

## Safety Protections
To prevent hardware damage, the absolute motor position is strictly constrained to ±75 pulses. If the motor receives a command that pushes it beyond these limits in the driven direction, the motor power is immediately zeroed out (`V_uygulanacak = 0`), placing the system into a fail-safe state.