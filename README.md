# PLC-Industrial-Automation-Practical-Examples
Practical industrial automation exercises using PLC Ladder Logic, covering timer-based sequencing, motor control, sealing circuits, machine interlocking, tank level control, two-hand operation logic, and automated lighting using OpenPLC.


## Objective

To develop practical PLC programming skills by implementing
industrial automation applications using Ladder Logic,
timers, memory bits, sealing circuits, interlocking,
and sensor-based control systems.

## Today's Topics

- Timer-Based Sequential Control
- Pulse Timer (TP)
- Multi-Location Motor Control
- Start and Stop Circuits
- Sealing and Holding Circuits
- Series and Parallel Logic
- AND, OR and NOT Logic
- Control Relay Sequencing
- Machine Interlocking
- Automatic Tank Level Control
- Two-Hand Operation Logic
- Sensor-Based Lighting Automation

## Practical Experiments

### Experiment 1: Coolant Motor and Cutter Control

Developed a timer-based sequential control circuit for
a rubber cutting operation.

![SCREENSHOT](https://github.com/afnan-v-m/PLC-Industrial-Automation-Practical-Examples/blob/main/Screenshot%202026-12-29%20072719.png)

![SCREENSHOT](https://github.com/afnan-v-m/PLC-Industrial-Automation-Practical-Examples/blob/main/Screenshot%202026-12-29%20073713.png)

#### Working Principle

- The coolant motor starts when the process is activated.
- A pulse timer maintains coolant operation for 8 seconds.
- The cutter starts after the coolant interval is completed.
- An additional 10-second pulse timer and memory bit
  are used to control the subsequent sequence.

#### Concepts Practiced

- Pulse Timer (TP)
- Preset Time (PT)
- Elapsed Time (ET)
- Timer-Based Sequential Control
- Memory Bits
- Motor Interlocking

---

### Experiment 2: Fan Control from Three Locations

Developed a fan control circuit that allows operators
to start and stop a fan from three different locations.

![SCREENSHOT](https://github.com/afnan-v-m/PLC-Industrial-Automation-Practical-Examples/blob/main/Screenshot%202026-12-29%20073735.png)

![SCREENSHOT](https://github.com/afnan-v-m/PLC-Industrial-Automation-Practical-Examples/blob/main/Screenshot%202026-12-29%20073802.png)


#### Working Principle

- Three start inputs are connected in parallel.
- Three stop conditions are connected in series.
- Pressing any start button activates the fan.
- A sealing circuit maintains the fan operation.
- Pressing any stop button stops the fan.

#### Concepts Practiced

- Multi-Location Control
- Parallel Branches
- Series Connections
- Sealing Circuits
- Memory Bits
- Start/Stop Logic

---

### Experiment 3: Motor Control with Two Start and Stop Buttons

Implemented a motor control circuit using two start
buttons and two stop buttons.

![SCREENSHOT](https://github.com/afnan-v-m/PLC-Industrial-Automation-Practical-Examples/blob/main/Screenshot%202026-12-29%20074146.png)

![SCREENSHOT](https://github.com/afnan-v-m/PLC-Industrial-Automation-Practical-Examples/blob/main/Screenshot%202026-12-29%20074210.png)

#### Working Principle

- Pressing either start button activates the motor.
- The motor continues running after the start button
  is released.
- A holding contact maintains the motor output.
- Pressing either stop button deactivates the motor.

#### Concepts Practiced

- Motor Start/Stop Control
- Self-Holding Logic
- Stop Priority
- Normally Open Contacts
- Normally Closed Contacts

---

### Experiment 4: Multiple Condition-Based Fan Control

Developed a process fan control circuit using multiple
input conditions and Boolean logic.

![SCREENSHOT](https://github.com/afnan-v-m/PLC-Industrial-Automation-Practical-Examples/blob/main/Screenshot%202026-12-29%20075258.png)

![SCREENSHOT](https://github.com/afnan-v-m/PLC-Industrial-Automation-Practical-Examples/blob/main/Screenshot%202026-12-29%20075311.png)

#### Operating Conditions

The fan operates only when all the following conditions
are satisfied:

- Input 1 is OFF.
- Input 2 or Input 3 is ON.
- Input 5 and Input 6 are both ON.
- At least one of Inputs 7, 8 or 9 is ON.

#### Boolean Expression

FAN = NOT(I1) AND (I2 OR I3) AND I5 AND I6
      AND (I7 OR I8 OR I9)

#### Concepts Practiced

- AND Logic
- OR Logic
- NOT Logic
- Combined Boolean Expressions
- Multiple Input Conditions
- Conditional Output Control

---

### Experiment 5: Control Relay Sequential Operation

Implemented a sequential control circuit using two
switches, two control relays, and a pilot lamp.

![SCREENSHOT](https://github.com/afnan-v-m/PLC-Industrial-Automation-Practical-Examples/blob/main/Screenshot%202026-12-29%20080511.png)

![SCREENSHOT](https://github.com/afnan-v-m/PLC-Industrial-Automation-Practical-Examples/blob/main/Screenshot%202026-12-29%20080543.png)

#### Working Principle

- Closing Switch 1 activates Control Relay 1 (CR1).
- Control Relay 2 (CR2) can be activated by Switch 2
  only when Control Relay 1 is active.
- When Control Relay 2 is activated, Pilot Lamp 1
  turns OFF.
- The pilot lamp remains ON when CR2 is inactive.

#### Concepts Practiced

- Control Relay Logic
- Sequential Operation
- Conditional Output Activation
- Relay Interlocking
- Pilot Lamp Control

---

### Experiment 6: Three-Machine Interlocking System

Developed an interlocking control system for three
machines, each having independent start and stop buttons.

![SCREENSHOT](https://github.com/afnan-v-m/PLC-Industrial-Automation-Practical-Examples/blob/main/Screenshot%202026-12-29%20082028.png)

![SCREENSHOT](https://github.com/afnan-v-m/PLC-Industrial-Automation-Practical-Examples/blob/main/Screenshot%202026-12-29%20083403.png)

#### System Requirements

- Any individual machine can operate independently.
- Any two machines can operate simultaneously.
- All three machines must not operate simultaneously.
- Each machine has its own sealing circuit.
- Each machine can be stopped independently.

#### Operating Combinations

| Machine 1 | Machine 2 | Machine 3 | Status |
|-----------|-----------|-----------|--------|
| OFF | OFF | OFF | Allowed |
| ON | OFF | OFF | Allowed |
| OFF | ON | OFF | Allowed |
| OFF | OFF | ON | Allowed |
| ON | ON | OFF | Allowed |
| ON | OFF | ON | Allowed |
| OFF | ON | ON | Allowed |
| ON | ON | ON | Not Allowed |

#### Concepts Practiced

- Multiple Machine Control
- Logical Interlocking
- Independent Start/Stop Circuits
- Sealing Circuits
- Conditional Machine Operation
- Resource and Load Management

---

### Experiment 7: Automatic Tank Level Control

Developed an automatic water tank filling and draining
system using high-level and low-level sensor signals.

![SCREENSHOT](https://github.com/afnan-v-m/PLC-Industrial-Automation-Practical-Examples/blob/main/Screenshot%202026-12-29%20111722.png)

![SCREENSHOT](https://github.com/afnan-v-m/PLC-Industrial-Automation-Practical-Examples/blob/main/Screenshot%202026-12-29%20111755.png)

#### Working Principle

- The low-level signal activates the main inlet tap.
- The tank starts filling with water.
- A sealing circuit maintains the filling operation.
- When the high-level sensor is activated, the inlet
  tap closes.
- The outlet valve opens and starts draining the tank.
- When the low-level condition is reached, the outlet
  valve closes and the inlet tap opens again.
- The filling and draining cycle repeats automatically.

#### Concepts Practiced

- High-Level and Low-Level Sensors
- Automatic Filling and Draining
- Valve Control
- Sensor-Based Automation
- Sealing Circuits
- Output Interlocking
- Continuous Process Control

---

### Experiment 8: Two-Hand Machine Operation Logic

Implemented a basic two-hand machine operation concept
using left-hand and right-hand switch inputs.

![SCREENSHOT](https://github.com/afnan-v-m/PLC-Industrial-Automation-Practical-Examples/blob/main/Screenshot%202026-12-29%20112144.png)

![SCREENSHOT](https://github.com/afnan-v-m/PLC-Industrial-Automation-Practical-Examples/blob/main/Screenshot%202026-12-29%20112707.png)

#### Working Principle

- The main enable input must be active.
- Both left-hand and right-hand switches must be ON.
- The machine output activates only when all three
  input conditions are satisfied.
- Releasing either hand switch deactivates the output.

#### Concepts Practiced

- AND Logic
- Series Contact Configuration
- Conditional Machine Activation
- Two-Hand Control Fundamentals
- Machine Safety Awareness

#### Safety Note

This experiment demonstrates basic control logic only.
A standard PLC AND circuit does not provide certified
two-hand machine safety.

Actual industrial applications require appropriate
safety-rated controllers, simultaneous actuation
monitoring, anti-tie-down protection, restart prevention,
and validated safety measures.

---

### Experiment 9: Motor Control with Conditional Holding

Implemented a motor control circuit using two normally
open switches and a sealing contact.

![SCREENSHOT](https://github.com/afnan-v-m/PLC-Industrial-Automation-Practical-Examples/blob/main/Screenshot%202026-12-29%20115119.png)

![SCREENSHOT](https://github.com/afnan-v-m/PLC-Industrial-Automation-Practical-Examples/blob/main/Screenshot%202026-12-29%20115136.png)

#### Working Principle

- Both Switch A and Switch B must initially be ON
  to activate the motor.
- A sealing contact maintains the motor operation
  after Switch A is released.
- Switch B must remain ON during motor operation.
- Turning Switch B OFF stops the motor.
- Both switches must be active again to restart
  the motor.

#### Concepts Practiced

- Conditional Holding Logic
- Self-Latching Circuits
- Motor Control
- Maintaining Conditions
- Output Feedback Logic

---


#### Project Status

Requirement analysis completed.
Ladder Logic implementation and simulation are
not yet documented.

---

## Skills Learned

- PLC Ladder Logic Programming
- Timer-Based Automation
- Industrial Motor Control
- Multi-Location Start/Stop Control
- Sealing and Self-Holding Circuits
- Memory Bit Implementation
- Boolean Logic Implementation
- Sequential Control Systems
- Machine Interlocking
- Sensor-Based Process Control
- Automatic Tank Level Control
- Valve and Actuator Control
- Machine Safety Fundamentals
- Building Automation Fundamentals
- PLC Simulation and Debugging
- Industrial Problem-Solving

## Industrial Applications

- Manufacturing Production Lines
- Industrial Cutting Machines
- Coolant Control Systems
- Motor Control Panels
- Industrial Ventilation Systems
- Multi-Machine Control Systems
- Water Treatment Plants
- Automatic Tank Filling Systems
- Process Automation
- Building Management Systems
- Energy-Efficient Lighting Systems

## Tools Used

- OpenPLC Editor
- Ladder Diagram (LD)
- PLC Simulator
- PLC Debugger
- IEC 61131-3 Programming Concepts

## Future Improvements

- Validate timer reset and restart behaviour.
- Verify coolant flow before enabling the cutter.
- Implement motor overload and fault monitoring.
- Verify simultaneous machine start requests.
- Add sensor fault detection to tank level control.
- Study safety-rated PLCs and safety relays.
- Complete the automatic room lighting program.
- Implement HMI-based monitoring and control.
- Practice similar applications using Siemens TIA Portal.

## Conclusion

This practical session strengthened my understanding of
industrial PLC programming through application-based
Ladder Logic exercises.

The experiments helped me develop practical knowledge
of sequential control, motor operation, sealing circuits,
machine interlocking, timer-based automation, and
sensor-based process control.

Continuously improving my industrial automation skills
through consistent hands-on practice, simulation,
debugging, and industrial application-based learning.
