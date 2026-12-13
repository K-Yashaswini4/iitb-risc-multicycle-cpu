# Multi-Cycle 16-bit CPU in VHDL

A 16-bit multi-cycle processor written in VHDL and tested on an FPGA. A single shared datapath (ALU, register file, memory) is driven by a finite-state-machine controller. Each instruction steps through fetch, decode, execute, memory and write-back states, and the same hardware is reused across those cycles.

Course project, EE 224 (Digital Systems), IIT Bombay. A pipelined version of the same ISA is in [iitb-risc-pipelined-processor](https://github.com/K-Yashaswini4/iitb-risc-pipelined-processor).

## Instruction set

| Type | Instructions |
|---|---|
| Arithmetic and logic | `ADD`, `SUB`, `MUL`, `AND`, `OR`, `IMP` (implication), `ADI` |
| Immediate loads | `LHI` (load high immediate), `LLI` (load low immediate) |
| Memory | `LW`, `SW` |
| Control flow | `BEQ`, `JAL`, `JLR` |

## Design

The controller (`control_path.vhd`) decodes the opcode and generates the control signals for the datapath (`Data_path.vhd`). The datapath connects the program counter, memory, instruction register, register file and ALU through multiplexers. It also contains the sign extenders (`SE_6`, `SE_9`), the immediate-load units and a shifter.

The ALU is built bottom-up from gate-level components: 1-bit and 4-bit adders, a 16-bit adder, and separate 16-bit AND, OR, implication and subtraction units. Multiplication is handled by its own unit.

## Files

| File | Description |
|---|---|
| `CPU.vhd`, `Top.vhd` | Top-level CPU and FPGA wrapper |
| `control_path.vhd` | FSM controller |
| `Data_path.vhd` | Datapath |
| `ALU.vhd`, `SixteenBit*.vhd`, `16-bit_adder.vhdl`, `bit4ADD.vhd`, `FULLADDER1.vhd`, `1-bit_adder.vhdl`, `gates.vhdl` | ALU and its building blocks |
| `Multiplier.vhd` | Multiplier |
| `Register_file.vhd`, `register.vhd`, `Memory.vhd` | Register file and memory |
| `SE_6.vhd`, `SE_9.vhd`, `LHI.vhd`, `LLI.vhd`, `shift.vhd`, `mux.vhd`, `Muxes.vhd` | Supporting units |
| `hz_clock.vhd` | Clock divider so that execution can be followed on the board |
| `Testbench_CPU.vhd`, `Testbench_mul.vhd` | Testbenches |
| `EE 224 Design.pdf` | Design document |

## Running

1. Create a Quartus Prime project containing all `.vhd` and `.vhdl` files and set `Top.vhd` as the top-level entity.
2. Simulate with `Testbench_CPU.vhd`, then compile and program the board.
3. To run a different program, edit the initial contents of `Memory.vhd`.

Tools: VHDL, Intel Quartus Prime.
