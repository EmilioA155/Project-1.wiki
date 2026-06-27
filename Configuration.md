## Purpose
The configuration component initializes the system by reading input parameters from a configuration file.

## Data Storage
Data is stored in the GarageSystem structure, including:
- Number of garages (m)
- Capacity of each garage (n)
- File names for occupancy, customers, and interactions

## Functionality
The function readConfig() reads values from a text file using file I/O. It parses the number of garages and file names and stores them in the system.

This component ensures all required files are correctly identified before the simulation begins.