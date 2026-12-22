# Telemetry

Telemetry supports data acquisition, vehicle monitoring, and mission operations for Spark Racing Team. This repository brings together the onboard systems and software used to collect, present, and act on vehicle data.

## Work Areas

1. **Data Acquisition**
   - **BMS (Battery Management System):** Read and monitor battery pack measurements, including cell voltages, temperatures, and pack status. Surface warnings and fault information for the driver and engineering team.
   - **MC (Motor Controller):** Collect motor controller telemetry such as speed, torque demand, temperatures, voltage, current, and controller faults.
   - **BFPS (Brake Force Pressure Sensor):** Acquire brake pressure measurements and make them available for vehicle-state monitoring, analysis, and calibration.
   - **IMU + Magnetometer:** Capture inertial and magnetic measurements to support motion analysis, orientation estimates, and sensor-based vehicle monitoring.
   - **Display:** Present the driver with clear, timely vehicle data, warnings, and system status while keeping important information easy to read.
   - **DAQ integration:** Define interfaces, timestamps, and data formats so signals from different devices can be collected and correlated reliably.

2. **Web Dashboard**
   - Build a live dashboard for viewing vehicle signals, system health, and alerts.
   - Support logged-session review, plots, and comparisons to help engineers investigate runs and diagnose issues.

3. **Website**
   - Provide a public-facing home for the telemetry project, including its purpose, key features, and team updates.
   - Document setup, supported hardware, and project resources for contributors.

4. **Apps**
   - Develop companion applications and tools for configuring telemetry, inspecting data, and supporting testing and operations.
   - Keep interfaces consistent with the data formats and system status exposed by the DAQ.

5. **Autonomous Mission**
   - Support autonomous operation with telemetry for vehicle state, sensor health, and mission progress.
   - Provide the data needed to monitor mission phases, detect faults, and review performance after a run.

## Project Status

This README outlines the planned work areas. Hardware interfaces, signal definitions, and implementation details should be documented as they are finalized.
