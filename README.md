<div align="center">

# Disaster Response & Payload Delivery Robot

### Intelligent Robotic Platform for Natural Disaster Response

**California State University, Northridge**  
ECE 528 — Robotics | Fall 2026  
Jose Flores and Erendira Miranda


![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-4-C51A4A?style=for-the-badge&logo=raspberrypi)
![C](https://img.shields.io/badge/Embedded-C-00599C?style=for-the-badge&logo=c)
![YOLO](https://img.shields.io/badge/Computer%20Vision-YOLO-00A98F?style=for-the-badge)
![TI](https://img.shields.io/badge/Texas%20Instruments-Controller-CC0000?style=for-the-badge)
![CAD](https://img.shields.io/badge/Mechanical%20Design-3D%20Printing-orange?style=for-the-badge)

</div>

---

## Project Overview

This project presents a robotic platform designed to support natural disaster response operations. The system integrates computer vision, embedded control, and a mechanical payload delivery mechanism to explore how robotics can assist in environments where human access may be difficult or hazardous.

A Raspberry Pi 4 serves as the high-level perception computer, processing camera imagery using YOLO-based object detection. It communicates with a Texas Instruments (TI) control board responsible for low-level robotic control. The embedded control software is written in C.

The robot incorporates a custom 3D-printed enclosure designed to accommodate a top-mounted solar panel and a dual-servo mechanism for delivering payloads, such as small emergency supplies.

## Project Objectives

- Explore robotic assistance in natural disaster environments.
- Integrate camera-based object detection with embedded control hardware.
- Establish communication between the Raspberry Pi 4 and TI control board.
- Implement low-level control software in C.
- Develop a dual-servo payload delivery mechanism.
- Integrate a custom 3D-printed enclosure with provisions for a solar panel.

## System Architecture

```mermaid
flowchart TD
    A[Camera] --> B[Raspberry Pi 4]
    B --> C[YOLO Object Detection]
    C --> D[TI Control Board]
    D --> E[Robot Control System]
    D --> F[Payload Delivery Mechanism]
    F --> G[Servo 1]
    F --> H[Servo 2]
```

The architecture separates high-level perception from low-level embedded control, allowing each processing platform to focus on its respective responsibilities.

## Hardware Components

| Component | Function |
| :--- | :--- |
| Raspberry Pi 4 | Image processing and high-level perception |
| Camera | Captures environmental imagery |
| Texas Instruments control board | Low-level robotic control and actuator management |
| Two servo motors | Mechanical payload delivery |
| Solar panel | Intended solar energy integration |
| 3D-printed enclosure | Component housing and mechanical integration |

## Software Implementation

### Computer Vision — Raspberry Pi 4

The Raspberry Pi processes camera imagery using YOLO-based object detection. The perception subsystem provides environmental information to the embedded control system.

### Embedded Control — Texas Instruments

The TI board runs embedded C software responsible for robotic control and coordination of the payload delivery mechanism. Communication between the Raspberry Pi and the TI board connects the perception and control subsystems.

### Payload Delivery Mechanism

The mechanical delivery subsystem uses two servo motors to operate a payload release mechanism. Its intended application is the delivery of small supplies in disaster response scenarios.

## Mechanical Design & Solar Integration

The custom 3D-printed enclosure is designed to house the robotic electronics and accommodate a solar panel on its upper surface. The solar integration explores the potential for supplemental renewable energy in field robotics; charging performance and operating endurance are not established here.

<!-- Add project photographs here after uploading them. Example:
![Robot prototype](images/robot.jpg)
![CAD design](images/cad.png)
-->

## Repository Organization

Suggested directory layout (update to match the uploaded files):

```text
528-Robotics-FInal-Project/
├── raspberry-pi/       # Computer vision source code
├── ti-controller/      # Embedded C control software
├── cad/                # 3D printing and mechanical design files
├── docs/               # Report, wiring and technical diagrams
├── images/             # Prototype photographs
└── README.md
```

## Installation & Setup

Clone the repository:

```bash
git clone https://github.com/Flores-Jose/528-Robotics-FInal-Project.git
cd 528-Robotics-FInal-Project
```

### Raspberry Pi Setup

1. Configure the Raspberry Pi 4 and camera.
2. Install the dependencies required by the computer vision source code.
3. Configure the YOLO model and communication interface.
4. Run the perception application using its documented entry point.

### TI Control Board Setup

1. Open the embedded C project using the development environment appropriate for the TI board.
2. Configure the board, communication interface, and actuator connections.
3. Build and flash the embedded control firmware.
4. Verify the communication link and servo operation before integrated testing.

> Exact board model, dependencies, pin assignments, communication protocol, and build/run commands must be documented alongside the uploaded source code before final submission.

## Testing & Validation

The following tests are recommended for evaluating the integrated prototype. Results should be recorded using actual experimental observations.

| Test | Validation objective |
| :--- | :--- |
| Object detection | Verify recognition of intended objects |
| Board communication | Verify data exchange between processing platforms |
| Embedded control | Verify expected robotic control behavior |
| Servo operation | Verify reliable payload release |
| Mechanical integration | Verify enclosure fit and component mounting |
| Power system | Verify electrical compatibility and power availability |

## Future Improvements

- Autonomous navigation and obstacle avoidance.
- Expanded disaster-specific object detection capabilities.
- Remote monitoring and telemetry.
- Solar charging and battery management optimization.
- Improved environmental protection for field deployment.

## References

- [Raspberry Pi Documentation](https://www.raspberrypi.com/documentation/)
- [Texas Instruments](https://www.ti.com/)
- [Ultralytics YOLO Documentation](https://docs.ultralytics.com/) — general YOLO reference; replace or supplement with the actual implementation used.

Add the specific libraries, model versions, datasheets, and other resources used in the project.

## Author

**Jose Flores**  
California State University, Northridge  
ECE 528 — Robotics | Fall 2026

---

<div align="center">

**Robotics for Humanitarian Assistance & Disaster Response**

</div>
