<h1 align="center">📡 UART Transceiver — Verilog / FPGA</h1>

<p align="center">
  A fully functional <strong>UART communication core</strong> implemented in Verilog and synthesized on FPGA using Vivado.<br/>
  Supports 115200 baud with 16x oversampling, FSM-driven TX/RX, framing error detection, and loopback simulation.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Verilog-HDL-orange?style=for-the-badge&logo=verilog&logoColor=white"/>
  <img src="https://img.shields.io/badge/Vivado-FPGA%20Design-E01F27?style=for-the-badge&logo=xilinx&logoColor=white"/>
  <img src="https://img.shields.io/badge/Baud%20Rate-115200-blue?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Clock-100%20MHz-6f42c1?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge"/>
</p>

---

## 📌 Overview

This project implements a complete **UART (Universal Asynchronous Receiver/Transmitter)** transceiver in Verilog, designed as a **Digital System Design (DSD)** course project. The design includes a parametric baud rate generator, a finite state machine–based transmitter, a robust receiver with mid-bit sampling, and a loopback testbench for full end-to-end verification.

> **Default Config:** 100 MHz clock &nbsp;|&nbsp; 115200 baud &nbsp;|&nbsp; 8 data bits &nbsp;|&nbsp; No parity &nbsp;|&nbsp; 1 stop bit (8N1)

---

## ⚙️ How It Works

The design is split into four cooperating modules, connected through the `uart_top` wrapper:

| Step | Module | Description |
|------|--------|-------------|
| 1 | **`baud_rate_generator`** | Divides the 100 MHz clock to produce a 16x oversampled baud tick (~54 clocks per tick at 115200 baud) |
| 2 | **`uart_tx`** | FSM-driven transmitter — serializes 8-bit data with start + stop bits, LSB first, 16 ticks per bit |
| 3 | **`uart_rx`** | FSM-driven receiver — detects start bit edge, samples at mid-bit (tick 7 / tick 15), checks stop bit for framing errors |
| 4 | **`uart_top`** | Top-level wrapper that instantiates and connects all three submodules into a single unified interface |

---

## 📁 Project Structure

```
UART_Project/
│
├── UART_Project.srcs/
│   ├── sources_1/new/
│   │   └── uart_design.v      # All design modules: baud_gen, uart_tx, uart_rx, uart_top
│   └── sim_1/new/
│       └── uart_test.v        # Loopback testbench with send/check tasks and timeout
│
├── UART_Project.xpr            # Vivado project file
├── vivado.jou                  # Vivado journal log
├── vivado.log                  # Vivado session log
└── README.md
```

> **Note:** `UART_Project.cache/`, `UART_Project.hw/`, `UART_Project.ip_user_files/`, and `UART_Project.sim/` are Vivado-generated build artifacts and should be excluded via `.gitignore`.

---

## 🚀 Getting Started

### Prerequisites

- **Vivado Design Suite** (2020.x or later) — for synthesis and simulation
- **ModelSim / Vivado Simulator** — for running the testbench
- A compatible **Xilinx FPGA board** (e.g., Basys 3, Nexys A7) for hardware testing

---

### Step 1 — Open the Project in Vivado

Launch Vivado and open the existing project file:

```
File → Open Project → Select UART_Project.xpr
```

Or open from the Vivado Tcl console:

```tcl
open_project UART_Project.xpr
```

---

### Step 2 — Run Simulation (Loopback Testbench)

In Vivado, navigate to:

```
Flow Navigator → Simulation → Run Simulation → Run Behavioral Simulation
```

The testbench (`uart_test.v`) runs three loopback tests:

| Test | Byte Sent | Expected Result |
|------|-----------|-----------------|
| 1 | `0xA5` | `PASS: Got 0xA5` |
| 2 | `0x3C` | `PASS: Got 0x3C` |
| 3 | `0xFF` | `PASS: Got 0xFF` |

Expected console output:
```
Starting UART Test (Loopback)...
PASS: Got 0xa5
PASS: Got 0x3c
PASS: Got 0xff

ALL TESTS PASSED!
```

---

### Step 3 — Synthesize & Implement (FPGA)

Run the full implementation flow from the Vivado Flow Navigator:

```
Run Synthesis → Run Implementation → Generate Bitstream
```

Then program the FPGA:

```
Open Hardware Manager → Open Target → Program Device
```

---

## 🎨 Module Parameters

All key parameters are configurable at the top level via `uart_top`:

| Parameter | Default Value | Status | Description |
|-----------|---------------|--------|-------------|
| `CLK_FREQ` | `100_000_000` | ✅ Active | System clock frequency in Hz |
| `BAUD_RATE` | `115200` | ✅ Active | UART baud rate |
| `DATA_WIDTH` | `8` | ✅ Active | Number of data bits per frame |

---

## 🛠️ Tech Stack

| Technology | Role |
|------------|------|
| **Verilog HDL** | Hardware description and RTL design |
| **Vivado Design Suite** | Synthesis, implementation, simulation |
| **FSM (Finite State Machine)** | Controls TX and RX state transitions |
| **16x Oversampling** | Robust mid-bit sampling for noise immunity |
| **Loopback Testbench** | End-to-end functional verification (TX → RX) |

---

## ⚠️ Tips for Best Results

- **Static timing analysis** — Always check timing reports after implementation to ensure no setup/hold violations at 100 MHz.
- **Reset before transmit** — Assert `reset` for at least 10 clock cycles before initiating any `tx_start` pulse.
- **Loopback verification** — The testbench wires `tx_serial` directly to `rx_serial`; test in hardware by physically looping the TX and RX pins.
- **Baud mismatch** — If connecting to a host PC, ensure the serial terminal baud rate matches `BAUD_RATE` exactly (115200, 8N1).
- **Framing errors** — A `rx_framing_error` flag is raised if the stop bit is not detected high; check for signal integrity issues on the RX line.

---

## 📄 License

This project is released under the [MIT License](LICENSE) — free to use, modify, and distribute for educational and personal purposes.

---

<p align="center">
  Built with 🔧 Verilog &nbsp;·&nbsp; Synthesized on FPGA via Xilinx Vivado &nbsp;·&nbsp; Verified at 115200 baud
</p>
