# Smart Sensor ASIC – Design Specification

**Version:** 0.1  
**Status:** Draft  
**Date:** 16 December 2026

## 1. Project Objective

Design and verify a smart temperature monitoring ASIC using SystemVerilog, UVM and AI-assisted engineering workflows.

The project combines digital design, mixed-signal modeling, signal processing, memory architectures, communication interfaces and functional safety concepts.

The objective is to demonstrate an end-to-end ASIC design and verification workflow, from requirements definition to verification sign-off.

## 2. System Architecture

The system consists of the following functional blocks:

- Temperature sensor model
- Low-pass RC filter
- Comparator with hysteresis
- Digital signal processing controller
- Configuration and status registers
- SRAM sample buffer
- DRAM behavioral model
- Digital DRAM controller
- Parity and ECC logic
- Interrupt controller
- APB communication interface

## 3. Functional Requirements

### 3.1 Sensor and Mixed-Signal Processing

| ID | Requirement |
|---|---|
| REQ-001 | The system shall accept a modeled temperature sensor signal. |
| REQ-002 | The low-pass filter shall reduce high-frequency sensor noise. |
| REQ-003 | The system shall detect when the temperature exceeds a configurable threshold. |
| REQ-004 | Hysteresis shall prevent repeated alarm switching near the threshold. |
| REQ-005 | The system shall support configurable temperature sampling. |

### 3.2 Registers and Communication

| ID | Requirement |
|---|---|
| REQ-006 | Configuration and status registers shall be accessible through APB. |
| REQ-007 | The system shall support read-only and read-write registers. |
| REQ-008 | Reset shall initialize all registers to their specified default values. |

### 3.3 SRAM

| ID | Requirement |
|---|---|
| REQ-009 | SRAM shall store recent temperature samples. |
| REQ-010 | SRAM shall support addressed read and write operations. |
| REQ-011 | The SRAM buffer shall support circular addressing. |
| REQ-012 | SRAM data integrity shall be monitored using parity. |

### 3.4 DRAM

| ID | Requirement |
|---|---|
| REQ-013 | DRAM shall provide volatile storage for temperature sample history. |
| REQ-014 | The DRAM model shall support row and column addressing. |
| REQ-015 | The DRAM controller shall support ACTIVATE, READ, WRITE, PRECHARGE and REFRESH commands. |
| REQ-016 | The DRAM controller shall perform periodic refresh operations. |
| REQ-017 | The DRAM controller shall comply with defined timing constraints, including tRCD, tRP and tRAS. |
| REQ-018 | The DRAM model shall support simulation of data corruption caused by refresh violations. |

### 3.5 Error Detection and Functional Safety Concepts

| ID | Requirement |
|---|---|
| REQ-019 | The system shall support SECDED ECC for DRAM data. |
| REQ-020 | Single-bit ECC errors shall be detected and corrected. |
| REQ-021 | Double-bit ECC errors shall be detected and reported. |
| REQ-022 | The verification environment shall support controlled fault injection. |
| REQ-023 | Detected memory errors shall be reported through status registers. |

### 3.6 Interrupts and Reset

| ID | Requirement |
|---|---|
| REQ-024 | The system shall generate an interrupt upon detecting overheating. |
| REQ-025 | The system shall generate an interrupt upon detecting an uncorrectable memory error. |
| REQ-026 | The system shall support interrupt masking and clearing. |
| REQ-027 | Reset shall initialize the controller to a defined operational state. |

## 4. Verification Strategy

The verification environment shall include:

- Directed testing
- Constrained-random verification
- UVM sequences, drivers and monitors
- Reference models and scoreboards
- UVM register abstraction layer
- SystemVerilog assertions (SVA)
- Functional coverage
- Code coverage
- Assertion coverage
- Formal verification of selected digital properties
- Fault injection
- Requirements traceability
- Automated regression testing
- Verification reporting and sign-off

## 5. Development Roadmap

### Phase 1 – Project Setup

- GitHub repository
- Design specification
- Verification plan
- Simulation environment

### Phase 2 – SystemVerilog Fundamentals

- Digital comparator
- Hysteresis controller
- Counters and timers
- Directed testbench
- Basic assertions

### Phase 3 – Mixed-Signal Modeling

- Temperature sensor model
- Real-number modeling (RNM)
- RC low-pass filter
- Noise generation
- Comparator verification

### Phase 4 – Registers and Communication

- Register bank
- APB slave interface
- Register verification
- UVM register model

### Phase 5 – SRAM Verification

- SRAM behavioral model
- Circular sample buffer
- Parity generation and checking
- Memory verification

### Phase 6 – DRAM Verification

- DRAM behavioral model
- DRAM controller
- Row and column addressing
- Command sequencing
- Refresh management
- Timing verification

### Phase 7 – ECC and Fault Injection

- Hamming code
- SECDED implementation
- Single-bit and double-bit error injection
- Error reporting
- Interrupt verification

### Phase 8 – Advanced Verification

- UVM verification environment
- Constrained-random stimulus
- Functional coverage closure
- Assertion-based verification
- Formal verification
- System-level regression

### Phase 9 – Automation and Sign-off

- GitHub Actions
- Automated simulation and regression
- Coverage analysis
- Requirements traceability matrix
- Final verification report
- Evaluation of digital synthesis and potential tapeout feasibility

## 6. AI-Assisted Engineering

AI tools shall support:

- Requirements analysis
- RTL development
- Testbench development
- Code review
- Assertion generation
- Verification planning
- Debugging and regression analysis
- Technical documentation

All AI-generated code and specifications shall be reviewed and validated before acceptance.

## 7. Implementation Scope and Limitations

The project is intended for educational and portfolio purposes.

Analog real-number models and behavioral DRAM models are simulation models and are not directly synthesizable.

The DRAM controller shall implement a simplified DRAM protocol for educational purposes rather than full JEDEC compliance.

Potential tapeout shall be limited to suitable synthesizable digital components, subject to technology and resource constraints.

Functional safety concepts shall be explored without claiming compliance or certification under IEC 61508 or EN ISO 13849.

Detailed timing parameters, memory sizes, register addresses and acceptance criteria shall be defined incrementally during development.
