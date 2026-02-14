# Custom 8-bit CPU Architecture on FPGA

## 📌 Overview
This project is a custom-designed, 8-bit Central Processing Unit (CPU) implemented entirely in SystemVerilog and deployed on an Intel DE10-Lite / DE1-SoC FPGA. The design bypasses high-level abstractions, focusing on raw RTL-level hardware design to build a functional datapath from the ground up, including a custom ALU, a multi-port register file, and memory-mapped I/O. 

## ✨ Key Features
* **Custom Arithmetic Logic Unit (ALU):** Performs 8-bit Addition, Subtraction, Multiplication, and Bitwise AND operations. It actively calculates and outputs 6 critical condition codes (Negative, Zero, Carry, Borrow, Add Overflow, and Sub Overflow) to track computation states.
* **Dual-Read Register File:** Features 4 general-purpose 8-bit registers (`R0`-`R3`) utilizing asynchronous read ports for immediate data fetching and synchronous write ports to ensure clock-aligned state updates.
* **Integrated Memory & Hardware I/O:** Incorporates 128 bytes of internal RAM for data storage. The architecture implements **Memory-Mapped I/O**, where memory addresses `≥128` automatically route data to a dedicated output register mapped to the board's 7-segment displays.
* **Hardware-Driven Instruction Control:** The CPU's control signals (Write Enable, Register Select, ALU Opcode, and Immediate toggles) are mapped directly to physical FPGA switches, allowing for manual, clock-by-clock execution and debugging of the datapath.

## ⚙️ Technical Implementation & Module Breakdown
* **Language:** SystemVerilog (RTL Design)
* **Hardware:** Intel DE10-Lite (MAX 10) / DE1-SoC FPGA
* **Visualization:** Output registers and ALU states are routed through a custom combinational hex-decoder (`sevenseg`) for real-time visual feedback on the board.

### Core Modules
* `alu`: The computational heart of the CPU. Handles signed/unsigned boundaries and exact flag generation using bitwise logic to accurately detect overflow states across different arithmetic operations.
* `regfile`: Manages temporary data retention. Designed to handle simultaneous multi-port access (`dataA` and `dataB`) in a single clock cycle.
* `cpu`: The top-level integration of the CPU datapath. Manages the internal bus routing between the register file, the ALU, and the 128-byte memory array, alongside immediate value injection (e.g., `0x01`, `0xFF`).
* `cpu_top`: The hardware wrapper. Maps the portable SystemVerilog CPU signals to the physical pins, switches, buttons, and displays of the targeted Intel FPGA.

## 🚀 Usage
1. Flash the compiled bitstream to the DE10-Lite or DE1-SoC board.
2. Use the hardware switches (`SW[9:0]`) to configure the instruction path:
   * `SW[9]`: Write Enable to Register A
   * `SW[8:7]` & `SW[6:5]`: Select Register A and B (`R0`-`R3`)
   * `SW[4:3]`: ALU Operation (00=ADD, 01=SUB, 10=MUL, 11=AND)
   * `SW[2]`: Enable Immediate Value
   * `SW[1:0]`: Select Immediate Value (0, 1, or 255)
3. Press `KEY[1]` to manually pulse the clock and execute the datapath operation.
4. View the resulting data and ALU condition flags on the 7-segment displays and LEDs.
