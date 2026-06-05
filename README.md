# UART (Universal Asynchronous Receiver-Transmitter) — Verilog RTL Design & Verification

![Language](https://img.shields.io/badge/Language-Verilog-blue)
![Simulator](https://img.shields.io/badge/Simulator-Questa%2010.6c-green)
![Coverage](https://img.shields.io/badge/Total%20Coverage-98.83%25-brightgreen)
![FSM Coverage](https://img.shields.io/badge/FSM%20Coverage-95.83%25-brightgreen)
![License](https://img.shields.io/badge/License-MIT-yellow)

A fully parameterized **UART transceiver** implemented in synthesizable Verilog RTL, verified with a self-checking testbench covering **90 directed test cases** across both Transmitter (TX) and Receiver (RX) paths. Functional coverage was measured using **Questa Sim**, achieving **98.83% total coverage**.

---

## Table of Contents

- [Overview](#overview)
- [Project Structure](#project-structure)
- [Architecture](#architecture)
  - [Baud Rate Generator](#1-baud-rate-generator--u_baudv)
  - [Transmitter](#2-uart-transmitter--u_xmitv)
  - [Receiver](#3-uart-receiver--u_recv)
- [UART Frame Format](#uart-frame-format)
- [Parameters](#parameters)
- [Testbench & Verification](#testbench--verification)
  - [Test Cases](#test-cases)
  - [Coverage Results](#coverage-results)
- [How to Simulate](#how-to-simulate)
- [Key Design Decisions](#key-design-decisions)
- [What I Learned](#what-i-learned)

---

## Overview

UART is one of the most fundamental serial communication protocols in embedded systems and digital design. This project implements a complete **16x oversampled UART** from scratch in Verilog — no external IPs, no behavioral shortcuts.

**Design goals:**
- Synthesizable RTL — every construct maps to actual hardware
- Parameterized width and optional parity support
- Robust against real-world noise: start-bit glitch filtering, mid-transmission reset, stop-bit error handling
- Verified via a self-checking testbench with pass/fail counters

---

## Project Structure

```
uart-verilog/
├── rtl/
│   ├── u_baud.v        # Baud rate clock generator
│   ├── u_xmit.v        # UART Transmitter FSM
│   └── u_rec.v         # UART Receiver FSM
├── tb/
│   └── tb.v            # Self-checking testbench (RX + TX)
├── sim/
│   └── coverage/
│       └── questa_coverage_report.png   # Questa functional coverage screenshot
├── docs/
│   └── uart_architecture.md            # Detailed architecture notes
└── README.md
```

---

## Architecture

The design consists of **three independent modules** that together form a complete UART transceiver:

```
             ┌──────────────────────────────────────────────┐
             │              UART Transceiver                 │
             │                                              │
  sys_clk ──►│  ┌─────────┐    baud_clk                    │
             │  │ u_baud  ├──────────┬──────────────────┐  │
  rst      ──►│  └─────────┘         │                  │  │
             │                       ▼                  ▼  │
  xmit_data─►│               ┌──────────────┐   ┌──────────────┐ ──► uart_tx
             │               │   u_xmit     │   │   u_rec      │ ◄── uart_rx
  xmitH    ──►│               │  (TX FSM)    │   │  (RX FSM)    │
             │               └──────────────┘   └──────────────┘
             │                                        │
             │                                   rec_data ──►
             └──────────────────────────────────────────────┘
```

### 1. Baud Rate Generator — `u_baud.v`

Generates a **16x oversampled baud clock** from the system clock using integer division with rounding. This oversampling clock drives both TX and RX FSMs.

**Clock divider formula:**
```
divisor = round(SYS_CLK_FREQ / (BAUD_RATE × 16 × 2))
```

The module uses `localparam` and remainder-based rounding to minimize baud rate error — no floating point, purely synthesizable.

| Parameter        | Default         |
|------------------|-----------------|
| `SYS_CLK_FREQ`   | 10,000,000 Hz   |
| `BAUD_RATE`      | 115,200 bps     |

### 2. UART Transmitter — `u_xmit.v`

A **5-state Mealy FSM** that serializes parallel data onto the UART TX line.

```
  sIdle ──(xmitH=1)──► sStart ──(delay==15)──► sData ──(last bit)──► [sParity] ──► sStop ──► sIdle
```

| State    | Action                                      |
|----------|---------------------------------------------|
| `sIdle`  | TX line held HIGH (idle mark), waits for `xmitH` |
| `sStart` | Drives TX LOW for 16 baud ticks (start bit) |
| `sData`  | Serializes bits LSB-first, 16 ticks/bit     |
| `sParity`| Transmits even parity bit (if enabled)      |
| `sStop`  | Drives TX HIGH for 16 baud ticks (stop bit) |

**Key signals:**

| Signal            | Direction | Description                          |
|-------------------|-----------|--------------------------------------|
| `xmitH`           | Input     | Transmit trigger (high = start TX)   |
| `xmit_dataH[7:0]` | Input     | Parallel data to transmit            |
| `uart_xmit_dataH` | Output    | Serial TX line                       |
| `xmit_active`     | Output    | High during active transmission      |
| `xmit_doneH`      | Output    | Pulses high when frame complete      |

### 3. UART Receiver — `u_rec.v`

A **4-state FSM** that samples the RX line at the midpoint of each bit using 16x oversampling.

```
  sIdle ──(start detected after 16 ticks)──► sStart ──(all bits received)──► [sParity] ──► sStop ──► sIdle
```

**Start-bit glitch filtering:** The receiver only commits to `sStart` after observing the RX line LOW for **16 consecutive baud ticks**, rejecting short noise pulses.

**Mid-bit sampling:** Each data bit is sampled at `delay == 7` (the midpoint of the 16-tick bit window), maximizing noise immunity.

| State    | Action                                              |
|----------|-----------------------------------------------------|
| `sIdle`  | Monitors RX for a start bit, counts 16 LOW ticks   |
| `sStart` | Samples 8 data bits at mid-bit (delay==7)           |
| `sParity`| Checks received parity against XOR of data          |
| `sStop`  | Validates stop bit HIGH, latches `rec_dataH`        |

**Key signals:**

| Signal              | Direction | Description                          |
|---------------------|-----------|--------------------------------------|
| `uart_rec_dataH`    | Input     | Serial RX line                       |
| `rec_dataH[7:0]`    | Output    | Parallel received data               |
| `rec_busy`          | Output    | HIGH while frame reception is active |

---

## UART Frame Format

```
  Idle  Start    D0    D1    D2    D3    D4    D5    D6    D7  [Parity]  Stop   Idle
   ─────┐    ┌──────┬──────┬──────┬──────┬──────┬──────┬──────┬──────┬────────┐────
        │    │  b0  │  b1  │  b2  │  b3  │  b4  │  b5  │  b6  │  b7  │        │
        └────┘      └──────┴──────┴──────┴──────┴──────┴──────┴──────┘        └────
        ▲
     Start Bit (LOW)                                                      Stop Bit (HIGH)

  Each bit = 16 baud_clk ticks
  Sampling occurs at tick 7 (midpoint) of each bit window
```

---

## Parameters

All three modules are parameterized for easy reuse:

| Parameter       | Module     | Description                         | Default |
|-----------------|------------|-------------------------------------|---------|
| `DATA_WIDTH`    | TX, RX     | Number of data bits per frame       | `8`     |
| `PARITY_ENABLE` | TX, RX     | Enable even parity bit (0=off)      | `0`     |
| `SYS_CLK_FREQ`  | Baud Gen   | System clock frequency in Hz        | `10_000_000` |
| `BAUD_RATE`     | Baud Gen   | Desired baud rate in bps            | `115200` |

---

## Testbench & Verification

The testbench (`tb/tb.v`) is a **directed, self-checking** testbench. It drives stimulus, monitors outputs, and automatically tallies `PASS` / `FAIL` counts — no manual waveform inspection needed for basic validation.

### Test Cases

**Receiver (RX) — 45 test cases:**

| Task                        | Description                                                    |
|-----------------------------|----------------------------------------------------------------|
| `reciver(data)`             | Normal frame transmission — verifies `rec_busy` and `rec_dataH` |
| `reciver_stop_not(data)`    | Stop bit held LOW — verifies framing error handling            |
| `reciver_rst_btwn(data)`    | Reset asserted mid-frame — verifies clean state recovery       |
| `reciver_start_sample_glitch(data)` | Short noise pulse on start bit — verifies glitch filtering |
| `reciver_start_glitch(data)`| Full start-bit glitch — verifies the 16-tick filter           |

**Transmitter (TX) — 45 test cases:**

| Task                          | Description                                                    |
|-------------------------------|----------------------------------------------------------------|
| `transmitter(data)`           | Normal transmission — verifies start bit, all 8 data bits LSB-first, stop bit |
| `transmitter_rst_btwn(data)`  | Reset mid-transmission — verifies TX line returns to idle HIGH |
| `transmitter_data_changing(data)` | Input data changed after `xmitH` — verifies data is latched at frame start |

**Data patterns tested:** All-zeros (`0x00`), all-ones (`0xFF`), alternating bits (`0xAA`, `0x55`), walking ones, walking zeros, and random mixed patterns — covering all common data hazards.

### Coverage Results

Functional coverage was measured using **Questa Sim 10.6c**:

![Questa Coverage Report](sim/coverage/questa_coverage_report.png)

| Coverage Type    | Bins | Hits | Misses | Coverage  |
|------------------|------|------|--------|-----------|
| **Statements**   | 72   | 72   | 0      | **100%**  |
| **Branches**     | 61   | 61   | 0      | **100%**  |
| **FEC Conditions**| 17  | 17   | 0      | **100%**  |
| **Toggles**      | 122  | 120  | 2      | **98.36%**|
| **FSMs**         | 20   | 19   | 1      | **95.83%**|
| **→ States**     | 8    | 8    | 0      | **100%**  |
| **→ Transitions**| 12   | 11   | 1      | **91.66%**|
| **Total**        | —    | —    | —      | **98.83%**|

> **Note on uncovered items:** The 2 uncovered toggles correspond to internal counter bits that are structurally unreachable given the fixed 16-tick window. The 1 uncovered FSM transition is the `sParity → sIdle` error path in the receiver, which requires a specific parity mismatch scenario that falls outside the directed test suite.

---

## How to Simulate

### Questa Sim (used in this project)

```bash
# Compile all RTL and testbench
vlog rtl/u_baud.v rtl/u_xmit.v rtl/u_rec.v tb/tb.v

# Run simulation
vsim -c tb -do "run -all; quit"

# Collect coverage
vsim -c tb -coverage -do "run -all; coverage save uart.ucdb; quit"

# Generate HTML coverage report
vcover report -html uart.ucdb -htmldir covReport -details
```

### Icarus Verilog (open-source alternative)

```bash
# Compile
iverilog -o uart_sim rtl/u_baud.v rtl/u_xmit.v rtl/u_rec.v tb/tb.v

# Run
vvp uart_sim

# View waveforms (optional)
gtkwave dump.vcd
```

> **Note:** Add `$dumpfile("dump.vcd"); $dumpvars(0, tb);` inside the testbench `initial` block for GTKWave waveform capture.

---

## Key Design Decisions

**1. 16x oversampling for noise immunity**
Rather than sampling at exactly the baud rate, both TX and RX operate at 16× the baud rate. The receiver samples at the midpoint (`delay == 7`) of each bit window, providing maximum margin against clock skew and signal noise.

**2. Start-bit glitch rejection**
The receiver requires a full 16-tick LOW on the RX line before committing to `sStart`. A noise glitch shorter than one full baud period is silently ignored — no false frames triggered.

**3. Parameterized data width**
`DATA_WIDTH` is a module parameter, not a magic constant. The receiver uses `$clog2(DATA_WIDTH)` for the index register, keeping the design width-agnostic.

**4. Reset polarity**
Active-low asynchronous reset (`negedge sys_rst`) — consistent across all FSM modules for clean asynchronous initialization.

**5. Data latching on `xmitH`**
The transmitter latches `xmit_dataH` at the moment `xmitH` is asserted. Changing the input data during transmission has no effect on the ongoing frame — verified explicitly in `transmitter_data_changing`.

---

## What I Learned

- Designing clock domain-safe logic using a locally generated baud clock
- FSM design patterns in synthesizable Verilog — avoiding latches, handling resets cleanly
- How 16x oversampling provides noise immunity and mid-bit sampling works in practice
- Writing a self-checking testbench with task-based stimulus generation
- Running functional coverage analysis in Questa Sim and interpreting coverage holes
- The difference between statement, branch, toggle, and FSM coverage — and what each tells you about verification completeness

---

## License

MIT License — free to use, modify, and distribute with attribution.

---

*Designed and verified by [Your Name] | [Your LinkedIn] | [Your Email]*
