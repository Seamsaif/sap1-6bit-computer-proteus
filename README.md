# SAP-1 Architecture-Based 6-bit Computer

A Proteus implementation of a **6-bit computer based on the SAP-1 (Simple-As-Possible) architecture**. The project integrates the CPU datapath, memory, arithmetic unit, control sequencing, output display, and PCB-oriented subsystem designs.

## Project Overview

The computer uses a single 6-bit bus for data transfer and an 8 × 6-bit RAM for program and data storage. A 3-bit program counter addresses memory, while the accumulator and B register provide operands to a 6-bit ALU capable of addition and subtraction.

The instruction register and controller/sequencer generate the required control signals during fetch and execution cycles. The final design also includes an optimized decimal display and reduced instruction timing.

## Main Features

- Single 6-bit system bus
- 8 × 6-bit RAM
- 3-bit program counter
- Memory Address Register (MAR)
- 6-bit accumulator
- 6-bit B register
- 6-bit addition/subtraction ALU
- Instruction register
- Controller and sequencer
- Automatic/manual clock functionality
- Decimal output using 7-segment displays
- Binary-to-BCD/output display implementation
- Optimized 5-T-state instruction execution
- PCB-oriented subsystem designs

## Instruction Set

The implemented instruction set includes:

| Instruction | Function |
| --- | --- |
| `LDA` | Load data from memory into the accumulator |
| `ADD` | Add memory data to the accumulator |
| `SUB` | Subtract memory data from the accumulator |
| `OUT` | Transfer/display accumulator output |
| `HLT` | Halt computer operation |

## Repository Structure

```text
sap1-6bit-computer-proteus/
├── README.md
├── .gitignore
├── proteus/
│   ├── SAP1_6bit_Final.pdsprj
│   └── modules/
│       ├── Accumulator.pdsprj
│       ├── B_Register.pdsprj
│       ├── Clock_with_Frequency_Changer.pdsprj
│       ├── MAR_RAM_Input_Unit.pdsprj
│       ├── Output_Register.pdsprj
│       └── Program_Counter.pdsprj
├── pcb/
│   ├── AZ_PCB_Final.pdsprj
│   ├── Bus.pdsprj
│   ├── Clock_Control_IR_PC_PCB.pdsprj
│   ├── Display_Unit_PCB.pdsprj
│   └── MAR_RAM_Input_Unit_PCB.pdsprj
├── docs/
│   ├── Phase_A_B_Report.pdf
│   ├── Phase_C_D_E_Report.pdf
│   └── reference/
│       ├── EEE_4308_Project_Specification.pdf
│       └── Compact_Design_Reference.pdf
└── media/
    ├── screenshots/
    └── demo/
```

## How to Run

1. Install **Proteus Design Suite**.
2. Clone or download this repository.
3. Open `proteus/SAP1_6bit_Final.pdsprj` in Proteus.
4. Configure RAM with the desired instructions/data if required.
5. Select the appropriate clock mode.
6. Start the simulation.
7. Observe the program counter, registers, bus, ALU, control sequence, and output display.

## Individual Modules

The `proteus/modules/` directory contains separately developed/tested subsystem projects, including the accumulator, B register, clock, program counter, input/MAR/RAM unit, and output register.

## PCB-Oriented Designs

The `pcb/` directory contains PCB-oriented Proteus project files for major parts of the system, including bus, display, clock/control/IR/PC, and MAR/RAM/input sections.

## Documentation

The `docs/` directory contains the Phase A–B and Phase C–E reports. Additional project/reference documents are placed under `docs/reference/` so the main repository remains easy to navigate.

## Project Type

Academic team project in digital logic/computer architecture.

## My Contribution

Instruction register design , ALU design, Output (Display) unit design, 
Integration with 6-bit Bus design, PCB design (Input unit, MAR Address Selector & RAM).
- SAP-1 architecture or subsystem design
- Proteus schematic implementation
- ALU implementation
- Controller/sequencer implementation
- Module integration
- PCB design
- Simulation testing and debugging
- Report/documentation preparation

