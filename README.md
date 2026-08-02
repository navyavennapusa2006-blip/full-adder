# Full Adder using Verilog

## Project Description

A Full Adder is a combinational logic circuit that adds three 1-bit binary inputs:

- A
- B
- Cin (Carry Input)

It produces two outputs:

- Sum
- Cout (Carry Output)

A Full Adder is widely used in Arithmetic Logic Units (ALUs), processors, and multi-bit binary adders.

## Truth Table

| A | B | Cin | Sum | Cout |
|---|---|-----|-----|------|
| 0 | 0 |  0  |  0  |  0   |
| 0 | 0 |  1  |  1  |  0   |
| 0 | 1 |  0  |  1  |  0   |
| 0 | 1 |  1  |  0  |  1   |
| 1 | 0 |  0  |  1  |  0   |
| 1 | 0 |  1  |  0  |  1   |
| 1 | 1 |  0  |  0  |  1   |
| 1 | 1 |  1  |  1  |  1   |

## Logic Equations

Sum  = A ^ B ^ Cin

Cout = (A & B) | (B & Cin) | (A & Cin)

## Project Files

- full_adder.v
- full_adder_tb.v
- README.md

## Software Required

- ModelSim
- Vivado Simulator
- Icarus Verilog
- GTKWave (optional)

## Compilation

iverilog -o full_adder full_adder.v full_adder_tb.v

## Simulation

vvp full_adder

## Waveform

gtkwave dump.vcd
