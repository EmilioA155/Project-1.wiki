# QParking System

## Overview
QParking is a valet parking simulation system that manages multiple stack-based garages. The system assigns parking spaces, locates vehicles, processes customer requests, and updates the layout accordingly.

The system uses a Last-In-First-Out (LIFO) parking approach and maintains at least one empty garage to allow movement of cars during retrieval.

---

## Major Components

### 1. Configuration Loader
Reads the configuration file and initializes system parameters such as number of garages and file names.

### 2. Occupancy Loader
Reads the initial parking layout from a CSV file and stores it in the system.

### 3. Customer Manager
Handles customer data such as ID, name, phone number, and timing information.

### 4. Parking Assignment
Assigns cars to available parking spaces based on system rules.

### 5. Car Location
Finds the location of a car within the garages.

### 6. Reconfiguration System
Handles rearranging cars when a vehicle needs to be retrieved.

### 7. Interaction Processor
Reads and processes pickup (P:) and drop-off (D:) commands from the interaction file.

---

## System Diagram
<img width="2720" height="3120" alt="parking_system_architecture_v2" src="https://github.com/user-attachments/assets/1f162a51-5e5c-43fb-a523-5312d55747d3" />
 
---


## Links
- [[Configuration]]
- [[Occupancy]]
- [[Parking]]
- [[Find]]
- [[Reconfiguration]]
- [[Interactions]]