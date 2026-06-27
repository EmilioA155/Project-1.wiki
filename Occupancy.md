## Purpose
The occupancy component loads the initial parking layout into the system.

## Data Storage
The garage layout is stored in a 2D array (garages) in the GarageSystem structure. Each row represents a garage, and each column represents a parking space.

## Functionality
The function readOccupancy() reads a CSV file and fills the garages array. Each value represents either:
- -1 for an empty space
- A customer ID for an occupied space

This initializes the parking structure before any interactions occur.