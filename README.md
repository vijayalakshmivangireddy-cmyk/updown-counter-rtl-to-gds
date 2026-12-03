# 8-bit Up/Down Counter: RTL to GDSII

An 8-bit up/down counter written in Verilog and taken through the full
Cadence RTL-to-GDSII flow.

## What it does
- Counts up when `m = 1` and counts down when `m = 0`
- Asynchronous active-low reset (`rst = 0` clears the count to 0)
- 8-bit output `count[7:0]`, updated on the rising edge of `clk`

## Files
- `counter.v`: design (RTL)
- `counter_test.v`: testbench
- `screenshots/`: layout and clock tree images from Innovus

## Verification
The testbench applies a reset, counts up, applies a second reset,
then counts down, and the waveform is checked in simulation.

## Flow
1. Simulation of the RTL with the testbench
2. Synthesis in Cadence Genus
3. Place and route in Cadence Innovus, with clock tree synthesis
4. Final layout exported as GDSII

## Results
![Final layout](screenshots/innovus_layout.png)
Final placed and routed layout in Cadence Innovus.

![Clock tree](screenshots/clock_tree.png)
Clock tree driving the 8 flip-flops.

## Tools
Verilog, Cadence (simulation, Genus, Innovus)
