# 🖥️ Multi-Cycle 16-bit CPU on FPGA (VHDL)

A **multi-cycle 16-bit processor** designed from the gate level up in VHDL: a shared datapath driven by a **finite-state-machine controller**, implemented and tested on an FPGA.

> Course project · EE 224 (Digital Systems), IIT Bombay

---

## 🧩 Architecture

```
            ┌──────────────────────────┐
   opcode ─▶│ control_path.vhd (FSM)    │── control signals ──┐
            └──────────────────────────┘                      ▼
 ┌──────────────────────────────────────────────────────────────────┐
 │ Data_path.vhd                                                    │
 │  PC ─▶ Memory ─▶ IR ─▶ Register File ─▶ ALU ─▶ Memory / RF        │
 │          SE6 / SE9 / LHI / LLI / shift / muxes                   │
 └──────────────────────────────────────────────────────────────────┘
```

Each instruction runs through a sequence of FSM states (fetch → decode → execute → memory → write-back), reusing the same ALU and memory across cycles.

## 📜 Supported instructions

| Type | Instructions |
|---|---|
| Arithmetic / logic | `ADD`, `SUB`, `MUL`, `AND`, `OR`, `IMP` (implication), `ADI` |
| Immediate loads | `LHI` (load high immediate), `LLI` (load low immediate) |
| Memory | `LW`, `SW` |
| Control flow | `BEQ`, `JAL`, `JLR` |

## 📁 Files

| File | Description |
|---|---|
| `CPU.vhd`, `Top.vhd` | Top-level CPU and FPGA wrapper |
| `control_path.vhd` | FSM controller |
| `Data_path.vhd` | Datapath wiring |
| `ALU.vhd` + `SixteenBit{and,or,imp,Sub}.vhd`, `16-bit_adder.vhdl`, `bit4ADD.vhd`, `FULLADDER1.vhd`, `1-bit_adder.vhdl`, `gates.vhdl` | ALU built bottom-up from gates |
| `Multiplier.vhd` | Multiplier unit |
| `Register_file.vhd`, `register.vhd`, `Memory.vhd` | Storage |
| `SE_6.vhd`, `SE_9.vhd`, `LHI.vhd`, `LLI.vhd`, `shift.vhd`, `mux.vhd`, `Muxes.vhd` | Supporting units |
| `hz_clock.vhd` | Clock divider for on-board observation |
| `Testbench_CPU.vhd`, `Testbench_mul.vhd` | Testbenches |
| `EE 224 Design.pdf` | Design document |

## ▶️ Running

1. Create a Quartus Prime project with all `.vhd`/`.vhdl` files and set `Top.vhd` as the top-level entity.
2. Simulate with `Testbench_CPU.vhd`, then compile and program the FPGA board.
3. Change the program by editing the contents of `Memory.vhd`.

## 🧰 Tech

`VHDL` · `Intel Quartus Prime` · `FPGA`

See also: the [6-stage pipelined version](https://github.com/K-Yashaswini4/iitb-risc-pipelined-processor).
