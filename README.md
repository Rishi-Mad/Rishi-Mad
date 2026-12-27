# Rishi Madipalli

**I design and verify digital hardware.** I study computer engineering at Purdue University (May 2028), and ASIC design and verification is the work I want to do.

[Portfolio](https://rishi-mad.github.io/) · [LinkedIn](https://www.linkedin.com/in/rishi-madipalli-123a89289/) · [Email](mailto:rishimadipalli@gmail.com)

## My chip

![A piece of the Pong chip layout in KLayout, with every layer visible](chip.png)

This is a piece of my two-player VGA Pong chip, straight from KLayout with every layer switched on. I took it from SystemVerilog to GDSII on SkyWater 130 nm.

| Cells | Tile | Clock | Signoff |
| --- | --- | --- | --- |
| 827 | 160×100 µm | 40 MHz | No setup or hold violations across 9 corners, clean Magic DRC and LVS |

**[Play it in your browser](https://rishi-mad.github.io/#pong)** or [look at its metal layers](https://rishi-mad.github.io/#layout).

## Experience

**Verification Engineer, System on Chip Extension Technologies** (August 2026 to present)
- Built UVM environments for 2 units of a 16-lane BF16 vector core, checked against a C++/DPI-C model. They reached 95.7% and 92.3% functional coverage and exposed 2 RTL bugs, in stall handling and rounding.
- Verified an async CDC FIFO with dual UVM agents and 6 SVAs. Checked 7,742 words with 0 mismatches and 100% functional coverage.

**ASIC Design Engineer, Purdue STARS** (January to May 2026)
- Designed the Pong chip above, with FSM-controlled physics, collision detection and 640×480 pixel generation at 60 Hz.
- Demonstrated live gameplay on an FPGA driving a monitor.

**Undergraduate Research, Vertically Integrated Projects** (August to December 2025)
- Designed a custom accelerator that offloads Dijkstra's algorithm from a RISC-V processor. It cut total runtime 15% (2,884 to 2,465 cycles) and instruction count 7% (921 to 858).

## Projects

- **DDR3 memory controller** (in progress): an AXI4 subordinate with split read and write paths, RAW hazard tracking, per-bank state, refresh and timing-aware scheduling. I'm building a UVM constrained-random environment to verify it.
- **USB full-speed peripheral**: a 12 Mb/s peripheral targeting 100 MHz, with a pipelined 32-bit AHB subordinate, a 64-byte FIFO, and TX and RX FSMs that support NRZI, bit stuffing, CRC-5 and CRC-16.
- **Systolic array**: the control and data-movement subsystem for a 64-PE (8×8) array with custom FP8 MAC units. It completes an 8×8 FP8 matrix multiplication in 38 cycles at 100 MHz.

## Skills

- **Languages:** SystemVerilog, VHDL, C, C++, Python, ARM and RISC-V assembly, Tcl, Bash
- **Verification:** UVM, SVA, constrained-random verification, functional coverage, reference models
- **Tools:** Questa/ModelSim, Synopsys Design Compiler, Verilator, Vivado, OpenLane, GTKWave, Git, Linux

## Relevant coursework

Computer Design & Prototyping · ASIC Design Lab · Digital System Design · Operating Systems Engineering · Microprocessor Systems & Interfacing · Data Structures & Algorithms · Advanced C Programming

![A snake eating my GitHub contributions](https://raw.githubusercontent.com/Rishi-Mad/Rishi-Mad/output/github-contribution-grid-snake.svg)
