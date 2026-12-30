# ideathon2026

# Fiber Optic Data Transfer Integrity Analyser

A low-cost FPGA-based design for analysing data transfer integrity over optical cable.

Built for **Nokia Ideathon 2026**.

![Full test setup](02-full-setup-overview.jpeg)

## Problem

A fibre link can pass a continuity check while its data is still being damaged. Bends, connector issues and interruptions can cause:

- **Data corruption:** received bits or frames differ from what was sent
- **Frame loss:** frames go missing or arrive out of order
- **Unrecovered data:** detecting an error does not bring the data back

These are possible symptoms of link degradation, not a unique signature of a specific fault.

## Solution

An FPGA test bed sends framed data over TOSLINK plastic optical fibre. The receiver checks the frames, counts errors and reports to a PC.

| Stage | Transmitter (JA PMOD) | Receiver (JXADC PMOD) |
|---|---|---|
| 1 | Build payload and frame | Receive and synchronise frames |
| 2 | Attach sequence number | Verify CRC / checksum |
| 3 | Generate CRC / checksum | Track sequence gaps |
| 4 | Encode with RLC | Decode RLC |
| 5 | Send through optical TX | Count errors and report to PC |

### Integrity metrics

- **Throughput:** sustained data rate
- **Bit-error rate (BER):** under test conditions
- **Frame loss:** missing or out-of-order frames
- **CRC and checksum:** detection and failure counts

## Hardware and tools

- Digilent Nexys A7-100T FPGA boards (two in the design)
- Laser diode transmitter module
- TOSLINK receiver port and converter
- TOSLINK plastic optical fibre cable
- Vivado Design Suite, Verilog HDL

![PMOD wiring](05-nexys-a7-pmod-wiring.jpeg)

## Project status

| Status | Item |
|---|---|
| Working | Optical continuity, integrity checks |
| In development | CRC, checksum, sequencing, RLC recovery |
| Planned | Lattice iCE40 + RP2040 pilot |

## Planned pilot

A compact analyser with integrity checks in a Lattice iCE40 FPGA, and an RP2040 for configuration, test control and PC reporting. Resource fit and achievable throughput are yet to be validated.

| Part | Estimated cost |
|---|---|
| RP2040 (chip) | ~$0.80 (₹70) |
| Lattice iCE40 (chip) | ~$3.50 (₹300) |
| 2 × optical ports (SFP) | ~$3.50 (₹300) |
| 2-layer PCB and passives | ~$3.40 (₹290) |
| **Total** | **~$11.20 (₹960)** |

## Scope

The current proof of concept uses plastic TOSLINK fibre. Telecom-grade glass fibre and PON behaviour need separate validation.

## Team

- Jerome Antony Robin (ECE, III Year)
- Mukesh V J (ECE, II Year)
- B Reethika (ECE, II Year)

Easwari Engineering College

## AI usage

The idea and project direction are the team's own. AI (Claude by Anthropic) was used to assist with codebase development.
