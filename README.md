# Basic Computer

A 16-bit basic computer designed in [Logisim](http://www.cburch.com/logisim/), built for educational purposes to demonstrate fundamental computer architecture concepts.

## Overview

This project implements a von Neumann architecture computer with a 16-bit data path, featuring manual and automated control modes for simulation and learning.

## Architecture

### Registers

| Register | Width  | Description                        |
|----------|--------|------------------------------------|
| AC       | 16-bit | Accumulator (primary working register) |
| DR       | 16-bit | Data Register                      |
| TR       | 16-bit | Temporary Register                 |
| AR       | 7-bit  | Address Register                   |

### Components

- **ALU** — Supports addition, subtraction, multiplication, and bitwise AND operations
- **Control Unit (CU)** — Handles instruction decoding and sequencing via a counter and 4-bit decoder
- **RAM** — 128 locations (7-bit addressing), 16-bit data width
- **7-Segment Display** — Visual output with BCD conversion (16-bit Double Dabble)

### Circuits

| Circuit               | Purpose                                  |
|-----------------------|------------------------------------------|
| `main`                | Top-level processor integrating all parts |
| `ALU`                 | Arithmetic and logic operations           |
| `CU`                  | Control unit for instruction sequencing   |
| `Digital Number`      | Display module for numerical output       |
| `16 Bits Double Dabble` | BCD conversion for decimal display      |
| `Add 3`               | Utility circuit used in BCD conversion    |

## Getting Started

### Prerequisites

- [Logisim](http://www.cburch.com/logisim/) (version 2.7.1 or compatible)

### Running the Simulation

1. Open `Basic Computer.circ` in Logisim
2. Enable automated inputs and memory read
3. Run the simulation

## License

This project is provided for educational purposes.
