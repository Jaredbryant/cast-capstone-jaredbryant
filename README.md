# CAST Week 1 Capstone – Spot Patrol Data Analyzer


This project analyzes telemetry data collected from a simulated Boston Dynamics Spot patrol mission. The script reads sensor data from a CSV file, generates mission statistics, identifies sensor faults, calculates per-sensor averages, and produces a mission report.

The analyzer simulates a real robot mission analysis workflow:

Raw Sensor Data → Analysis → Fault Detection → Mission Report

---

## Features

### 1. Load Data

* Reads `spot_patrol_data.csv` using Python's `csv.DictReader`
* Stores each row as a dictionary in a list
* Loads 792 sensor readings

### 2. Mission Summary

Generates:

* Total sensor readings
* Number of patrol laps
* Number of unique waypoints
* Number of unique sensor types

### 3. Fault Detection

Identifies all sensor readings where:

```python
status != "OK"
```

The mission contained 13 faults.

### 4. Per-Sensor Averages

Calculates average values for all sensors across the mission and displays results sorted from highest average to lowest average.

### 5. Mission Report Generation

Creates a file named:

```text
mission_report.txt
```

The report includes:

* Generation timestamp
* Mission summary
* Fault detection results
* Per-sensor averages

---

## Faults Found

A total of 13 faults were detected during the mission.

### Proximity Faults

Several proximity sensor readings fell below the safe threshold, indicating Spot came very close to nearby obstacles:

* hallway_A
* hallway_B
* hallway_C
* hallway_D

### Motor Temperature Faults

Multiple motor temperature sensors exceeded safe operating temperatures in the server room:

* temp_motor_FL
* temp_motor_RL
* temp_motor_RR

These faults occurred while Spot was in the server_room waypoint.

---

## How to Run

### Run Inside the Container

```bash
python3 analyzer.py
```

### Run Over SSH (Required)

```bash
ssh root@localhost -p 2222 'python3 /workspace/interns-2026-week01-starter/analyzer.py'
```

---

## Technologies Used

* Python 3
* CSV Module
* Docker
* OpenSSH
* Ubuntu Linux

---

## Author

Jared Bryant

CAST Autonomous Research Program
Summer 2026