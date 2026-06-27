## Purpose
The interactions component processes customer requests such as parking and retrieving vehicles.

## Data Storage
Customer information is stored in an array of Customer structures.

## Functionality
The function processSamples() reads commands from a file. It handles:
- P: commands to retrieve vehicles
- D: commands to park new vehicles

It parses each line, creates customers when needed, and calls the appropriate functions to update the garage system.