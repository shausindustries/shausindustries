# Hi, I'm Shaurya 👋

**Digital IC & Microarchitecture Engineer | Aspiring Master's in Microelectronics & CompArch (Germany)**  
Focused on Processor Microarchitecture, RTL Design, Cache/Memory Subsystems, and Open-Source ASIC Implementation (SkyWater 130nm).

---

### 🔬 Core Technical Focus

- **Processor Microarchitecture**: 5-Stage In-Order Pipelines, Dynamic Branch Prediction (BHT/BTB), Hazard Resolution, Out-of-Order Execution concepts (ROB, Reservation Stations, CDB).
- **RTL & Hardware Design**: SystemVerilog (IEEE 1800), Verilog-2001, Structural & Behavioural Modeling.
- **Memory & Interconnect**: L1 Cache Controllers (Direct-Mapped / Write-Back), SRAM Bitcell Layout, Memory-Mapped Peripherals (GPIO, UART, I2C, Timers).
- **EDA & Physical Implementation**: Yosys Open Synthesis, SkyWater 130nm PDK (`sky130A`), Magic VLSI Layout, Ngspice, Xilinx Vivado.
- **Architectural Exploration**: C-based Instruction-Level Simulators, Microarchitectural Tradeoff Analysis (*Hennessy & Patterson* Quantitative Approach).

---

### 🛠️ Toolchain & Technical Stack

| Category | Technologies & Tools |
| :--- | :--- |
| **HDL & Languages** | SystemVerilog, Verilog, C/C++, Python |
| **Simulation & Verification** | Icarus Verilog (`iverilog`), GTKWave, ModelSim, Vivado XSIM, Verilator |
| **Synthesis & ASIC Flow** | Yosys, OpenLane / OpenROAD, Sky130 PDK, Xilinx Vivado |
| **Custom IC & Transistor** | Magic VLSI, Ngspice |
| **Architectures & ISAs** | RISC-V (RV32I), MIPS-32 |

---

### 🌐 Upstream Open-Source Silicon Contributions

| Project / Ecosystem | Focus Area | Status / PR | Details |
| :--- | :--- | :--- | :--- |
| **[lowRISC/ibex](https://github.com/lowRISC/ibex)** | RISC-V Core RTL | Upstream PR | Verification & RTL parameterization exploration |
| **[lowRISC/opentitan](https://github.com/lowRISC/opentitan)** | Silicon Root-of-Trust | Contributor | Open-source hardware tooling & IP validation |

┌───────────────────────────────────────────────────────────┐ │ M32_MCU_V1 │ │ 32-bit Pipelined Microcontroller SoC on Sky130 │ │ [Memory-Mapped UART | I2C | Timers | 32-line GPIO] │ └──────────────┬─────────────────────────────┬──────────────┘ │ │ ▼ ▼ ┌─────────────────────────────┐┌─────────────────────────────┐ │ Mips_32_processor ││ DirectCache │ │ 5-Stage Pipelined + OoO Core││ Direct-Mapped L1 Data Cache │ │ Forwarding, BHT/BTB, ROB/RS ││ Write-Back / Line Fill FSM │ └──────────────┬──────────────┘└─────────────┬───────────────┘ │ │ ▼ ▼ ┌─────────────────────────────┐┌─────────────────────────────┐ │ 6TSRAMBitcell ││ digital-arithmetic-units │ │ Full Custom Transistor Cell ││ Adders, Radix-4 Multiplier, │ │ Magic VLSI Layout in Sky130 ││ Non-Restoring Divider │ └─────────────────────────────┘└─────────────────────────────┘


- 🚀 **[M32_MCU_V1](https://github.com/shausindustries/M32_MCU_V1)**: 32-bit SoC integrating a pipelined CPU core with an on-chip peripheral subsystem (UART, I2C, Timers, GPIO) synthesized to Sky130 standard cells.
- ⚙️ **[Mips_32_processor](https://github.com/shausindustries/Mips_32_processor)**: Evolutionary CPU architecture: Single-Cycle $\rightarrow$ 5-Stage Pipeline with Forwarding/Stalls $\rightarrow$ 2-Bit Dynamic Branch Prediction $\rightarrow$ Tomasulo Out-of-Order Engine.
- ⚡ **[DirectCache](https://github.com/shausindustries/DirectCache)**: Synthesizable direct-mapped L1 cache controller with tag comparison, valid/dirty bit tracking, and write-back/write-allocate FSM.
- 📐 **[6TSRAMBitcell](https://github.com/shausindustries/6TSRAMBitcell)**: Custom IC layout of a 6T SRAM cell in Magic VLSI with transient stability analysis.
- 💻 **[ToyProcessor](https://github.com/shausindustries/ToyProcessor)**: Cycle-accurate, C-based instruction-level processor simulator for architectural exploration and disassembling.

---

### 📬 Contact & Links

- 💼 **LinkedIn**: [linkedin.com/in/your-profile](https://linkedin.com)
- 🎯 **Target**: MS in Germany (Winter 2027) | Digital Design & RISC-V Architecture Opportunities

---

### 🏛️ Featured Hardware Projects
