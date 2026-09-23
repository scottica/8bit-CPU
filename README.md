# 8-bit CPU Datapath on FPGA

## 📌 Overview
An 8-bit CPU datapath written in SystemVerilog and deployed on an Intel DE10-Lite / DE1-SoC FPGA. The design integrates an ALU, a dual-read register file, and 128 bytes of RAM with memory-mapped output. Control signals are set on the board's switches and each operation executes on a manual clock pulse, which makes every step of the datapath observable on hardware.

## ✨ Key Features
* **Arithmetic Logic Unit (ALU):** Performs 8-bit addition, subtraction, multiplication (lower 8 bits), and bitwise AND, and generates 6 condition flags: Negative, Zero, Carry, Borrow, Add Overflow, and Sub Overflow.
* **Dual-Read Register File:** 4 general-purpose 8-bit registers (`R0`–`R3`) with two asynchronous read ports and one synchronous write port.
* **Memory & Memory-Mapped Output:** 128 bytes of internal RAM. Stores to addresses `≥128` are routed to an output register driving the 7-segment displays.
* **Switch-Driven Control:** Write enable, register selects, ALU opcode, and immediate values are mapped to the board's switches for manual, clock-by-clock execution and debugging.
* **Verification:** The 7-segment decoder is verified with a self-checking SystemVerilog testbench (`sevenseg_tb.sv`) that applies test vectors from `sevenseg.tv` and reports mismatches.

## ⚙️ Module Breakdown
* `alu`: Arithmetic and logic operations with signed and unsigned flag generation.
* `regfile`: Register storage with simultaneous reads of two registers (`dataA`, `dataB`).
* `cpu`: Datapath integration of the register file, ALU, 128-byte memory, and immediate values (`0x01`, `0xFF`).
* `cpu_top`: Board wrapper mapping datapath signals to the FPGA's switches, keys, LEDs, and displays.
* `sevenseg`: Combinational hex-to-7-segment decoder.

## 🚀 Usage
1. Compile in Intel Quartus and program the DE10-Lite or DE1-SoC.
2. Configure the operation with the switches (`SW[9:0]`):
   * `SW[9]`: Write enable for register A
   * `SW[8:7]` & `SW[6:5]`: Select registers A and B (`R0`–`R3`)
   * `SW[4:3]`: ALU operation (00=ADD, 01=SUB, 10=MUL, 11=AND)
   * `SW[2]`: Enable immediate value
   * `SW[1:0]`: Select immediate value (0, 1, or 255)
3. Press `KEY[1]` to pulse the clock and execute the operation.
4. Read results and condition flags on the 7-segment displays and LEDs.

## 🔭 Possible Extensions
Adding a program counter, instruction memory, and decoder would turn this datapath into a full stored-program CPU.
