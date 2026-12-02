---
type: application-kind
domain: 09 Robotics, IoT & Embedded
category: Drones / UAV & autonomous vehicles
difficulty: 4
fit: 4
languages: [C, C++, Python, Rust]
stacks: [PX4, ArduPilot, NuttX, MAVLink, Gazebo, ROS 2, EKF2]
skills: [real-time control, state estimation, RTOS, sensor fusion, C/C++, debugging]
roles: [Embedded Firmware Engineer, Robotics Software Engineer, Drone Software Engineer]
maturity: growing
tags: [embedded, robotics, uav, rtos, control]
---

# Flight controller firmware

## 1. What it is
The real-time software running on a drone's autopilot board that fuses sensor data, estimates
attitude, and commands the motors to keep the vehicle stable and following a mission.

## 2. Under the hood
An RTOS (NuttX/ChibiOS) schedules a control loop at 1–8 kHz; an EKF fuses IMU/GPS/barometer;
a cascaded PID loop (attitude → rate → motor) drives the ESCs; MAVLink talks to ground control;
a navigator handles waypoints, failsafes, and RC/offboard inputs.

## 3. What exists today
PX4 Autopilot, ArduPilot, Betaflight, iNav, Cleanflight — all open source (read the EKF2 and
attitude-control sources first).

## 4. Best-fit stacks
- **Primary:** PX4 + NuttX + MAVLink + QGroundControl (mature, largest ecosystem)
- **Alternative:** ArduPilot (single firmware across vehicles) or Betaflight (racing, minimal)
- **Trade-off:** PX4 is modular but heavier; Betaflight is simpler but less general.

## 5. Languages
- **C/C++** — control loops, drivers, and RTOS are C/C++; PX4 is C++ with a C driver layer
- **Python** — ground-station scripts, simulation, and analysis (MAVSDK, pymavlink)
- **Rust** — emerging for safety-critical, memory-safe modules

## 6. Skills
Technical: RTOS, C/C++, state estimation (EKF), PID/control theory, sensor fusion, UART/SPI/I2C,
JTAG/SWD debugging, timing analysis. Conceptual: determinism, real-time scheduling, safety (failsafe),
hardware-in-the-loop testing.

## 7. Roles
- **Embedded Firmware Engineer** — mid/senior
  - Built a real-time flight control loop on an STM32/NuttX stack running at 1 kHz with deterministic timing
  - Integrated IMU/GPS sensor fusion via an EKF and validated attitude estimates in hardware-in-the-loop
- **Robotics Software Engineer** — mid
  - Ported a MAVLink offboard-control interface and drove waypoint missions from a ground station
  - Reduced sensor-to-actuator latency by 40% by profiling and re-timing the control pipeline

## 8. Clone + Constraint + Twist
- **Weekend** — Clone: a minimal attitude stabilizer · Constraint: one STM32 dev board, no autopilot HW · Twist: fly a paper-glider airframe with your own control tuning
- **Month** — Clone: PX4 offboard example · Constraint: runs fully in Gazebo sim first · Twist: a waypoint "air-drop" mission that reacts to a simulated payload release
- **Ambitious** — Clone: ArduPilot · Constraint: port one flight mode to a new (Rust) control module · Twist: add a failsafe that auto-lands on LiPo voltage sag you define

## 9. Build-first learning path
1. Flash PX4/ArduPilot to a $30 board and fly it in QGroundControl SITL (something runs day one)
2. Read EKF2 and the attitude controller; log and plot one flight
3. Change a PID gain, re-simulate, and observe the step response
4. Write a MAVLink Python script that sends a velocity command
5. Build the weekend Clone from scratch on a bare dev board

## 10. Related
- [[sensor-fusion|Sensor fusion (EKF/UKF)]]
- [[motion-control|Motor control (PID/FOC)]]
- [[ros-2|ROS 2 middleware]]
- [[rtos-kernels|RTOS kernels (FreeRTOS/Zephyr/NuttX)]]
