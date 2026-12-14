# RV32I CPU

## Overview

A 32-bit RISC-V processor designed and implemented in SystemVerilog based on the RV32I base integer ISA.

This project focuses on processor system architecture, RTL design, datapath integration, control logic, and verification through the incremental development of a RISC-V CPU.

Development begins with the design and verification of a single-cycle CPU, which sets the foundation for the intended 5-stage pipelined datapath implementation.

## Development Status

**Current implementation:** Single-cycle processor

- [x] Arithmetic Logic Unit
- [x] Register File
- [x] Immediate Generator
- [x] Main Instruction Decoder
- [x] ALU Control Unit
- [x] Branch Decision Unit
- [x] Program Counter
- [x] Instruction Memory
- [x] Data Memory
- [x] Single-Cycle Datapath Integration
- [ ] Comprehensive Instruction-Level Verification
- [ ] Five-Stage Pipelined Architecture
- [ ] Data Forwarding
- [ ] Hazard Detection
- [ ] Pipeline Stall and Flush Logic
- [ ] SystemVerilog Assertions
- [ ] Functional Coverage
- [ ] UVM Verification

## Technical Specifications

| Parameter | Specification |
|---|---|
| ISA | RISC-V RV32I |
| Datapath Width | 32 bits |
| Instruction Width | 32 bits |
| General-Purpose Registers | 32 |
| Register Width | 32 bits |
| Current Architecture | Single-Cycle |
| Target Architecture | Five-Stage Pipeline |
| HDL | SystemVerilog |
| Simulator | Verilator |

## Processor Architecture

The current single-cycle architecture includes instruction fetching, instruction decoding, execution, memory access, and register writeback within a single clock cycle.

### RTL Modules

| Module | Function |
|---|---|
| Program Counter | Manages instruction addresses and control flow |
| Instruction Memory | Stores and supplies processor instructions |
| Main Decoder | Generates datapath control signals |
| Register File | Provides register storage, operand access, and writeback |
| Immediate Generator | Extracts and extends instruction immediate values |
| ALU Control | Determines ALU operations from instruction fields |
| ALU | Performs arithmetic, logical, shift, and comparison operations |
| Branch Decision Unit | Evaluates conditional branch instructions |
| Data Memory | Handles data storage and retrieval |
| Multiplexers | Manage operand selection, writeback, and datapath routing |

## Instruction Support

The current datapath and control logic are designed to support the following instruction categories:

| Instruction Category | Operations |
|---|---|
| Register Arithmetic | ADD, SUB |
| Logical Operations | AND, OR, XOR |
| Shift Operations | SLL, SRL, SRA |
| Comparisons | SLT, SLTU |
| Immediate Operations | ADDI, ANDI, ORI, XORI, SLTI, SLTIU, SLLI, SRLI, SRAI |
| Memory Access | Load and store operations |
| Conditional Branches | BEQ, BNE, BLT, BGE, BLTU, BGEU |
| Upper Immediate | LUI, AUIPC |
| Jump Instructions | JAL, JALR |

Instruction-level verification is ongoing. Full RV32I architectural compliance has not yet been established.

## Testing and Verification

Functional verification is performed using SystemVerilog testbenches and Verilator.

Verification methods include:

- Module-level testing
- Self-checking testbenches
- Directed instruction testing
- Expected-versus-actual result comparisons
- Processor integration testing
- Waveform analysis
- Make-based simulation automation

### Processor Integration Test

An initial integration test executes the following instruction sequence:

| Instruction | Expected Result |
|---|---|
| ADDI x5, x0, 10 | x5 = 10 |
| ADDI x6, x0, 20 | x6 = 20 |
| ADD x7, x5, x6 | x7 = 30 |

This sequence verifies basic instruction decoding, immediate generation, register access, ALU execution, and register writeback.

Additional instruction sequences and corner-case tests are under development.

## Development Tools

- SystemVerilog
- Verilator
- Visual Studio Code
- Make
- Git and GitHub
- GTKWave / Surfer
- macOS

## Getting Started

### Prerequisites

- Verilator
- Make
- C++ compiler
- Waveform viewer (optional)

### Clone Repository

```bash
git clone https://github.com/mrclaudewatson/rv32i-cpu.git
cd rv32i-cpu
```

Build and simulation targets are defined in the repository's Makefile.

## Author

Claude Watson

B.S. Computer Engineering — University of South Florida

[GitHub](https://github.com/mrclaudewatson) | [LinkedIn](https://linkedin.com/in/claudegwatson)
