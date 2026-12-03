---
name: Pocket Titan — 4WD Autonomous Utility Rover (Preview)
tools: [ESP32, nRF52840, Python, Computer Vision, Autodesk Fusion, PETG-CF]
image: /assets/images/pocket-titan-preview.png
description: Heavy-duty modular 4WD utility rover built on aluminum extrusion and carbon-fiber reinforced polymers, combining dual-MCU telemetry, 9-DOF IMU sensor fusion, and ArUco visual tracking.
---

# **Pocket Titan — 4WD Utility Rover**

*Status: Active Hardware & Firmware R&D (Pre-Release Preview)*

![Pocket Titan Bench Preview](/assets/images/pocket-titan-preview.png){: .img-fluid .rounded .mb-4}

## **Overview**

**Pocket Titan** is a compact, high-torque 4WD utility rover engineered from the ground up to bridge the gap between lightweight hobbyist kits and overpriced industrial inspection platforms. Designed around rigid aluminum extrusion and multi-material `PETG-CF` / `TPU` structural fabrication, the chassis handles real mechanical loads, rough terrain, and modular payload mounting while staying field-serviceable with basic hand tools.

---

## **System Architecture**

* **Mechanical Chassis & Drivetrain:** Custom parametric CAD assembly modeled in **Autodesk Fusion**, pairing structural aluminum framing with carbon-fiber reinforced `PETG-CF` drivetrain housings and `TPU` shock/strain-relief interfaces for high-load traction.
* **Dual-MCU Control & Telemetry:** Split embedded architecture utilizing **ESP32** and **nRF52840** microcontrollers for deterministic motor control, low-latency wireless command links, power bus monitoring, and safety watchdog cutoffs.
* **State Estimation & Sensor Fusion:** Integrates a **BNO085 9-DOF IMU** for real-time heading, pitch/roll stability, and dead-reckoning corrections across uneven surfaces.
* **Edge Vision & Autonomous Following:** Onboard optical pipeline utilizing **OpenCV** and **ArUco** fiducial marker detection for target locking, relative pose estimation, and hands-free "follow-me" utility workflows.

---

## **Engineering Focus**

Most small rovers fail at the boundary between mechanical flex, noisy sensor data, and brownout conditions under heavy motor stall current. Pocket Titan focuses on:

1. **Isolated Power & Thermal Headroom:** Clean separation between high-current 4WD traction loads and logic/sensor rails so hard torque spikes never reset the compute bus.
2. **Parametric Manufacturability:** Every printed structural component is designed for zero-support or minimal-support fabrication with repeatable tolerances across standard core-XY printers.
3. **Modular Payload Rail:** Standardized top-deck mounting and serial/I2C expansion ports for swapping thermal cameras, LiDAR arrays, or utility towing hardware in minutes.

---

*CAD files, BOM, and firmware documentation are currently held private ahead of upcoming release. Live load-testing footage coming soon.*
