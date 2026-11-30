# Digital-Clock-Circuit
Design and simulation of a 24-hour digital clock using Verilog HDL with seconds, minutes, hours, and automatic rollover.

# Digital Clock Circuit Design Using Verilog HDL

## Project Overview
This project demonstrates the design and simulation of a 24-hour digital clock using Verilog Hardware Description Language (HDL).

The clock maintains hours, minutes, and seconds with automatic counting and rollover functionality.

## Features
- Seconds counter (00–59)
- Minutes counter (00–59)
- Hours counter (00–23)
- Automatic incrementing of time
- Reset functionality
- Automatic rollover from 23:59:59 to 00:00:00

## Tools and Technologies
- Verilog HDL
- EDA Playground
- Icarus Verilog Simulator

## Project Files
- `digital_clock.v` – Main digital clock design.
- `testbench.v` – Testbench for circuit verification.
- `simulation_results.png` – Simulation output screenshot.

## Working Principle
The clock uses a clock signal to increment the seconds counter. After 59 seconds, seconds reset to zero and minutes increment. After 59 minutes, minutes reset and hours increment. After 23 hours, the clock resets to 00:00:00.

## Simulation Results
The digital clock was simulated using a Verilog testbench. The simulation verifies time counting, reset operation, and 24-hour rollover.

## Learning Outcomes
- Understanding sequential circuits.
- Learning clock-based operations.
- Implementing counters using Verilog HDL.
- Understanding reset functionality.
- Performing digital circuit simulation.

## Conclusion
The project successfully demonstrates a 24-hour digital clock using Verilog HDL with automatic time counting and rollover functionality.
