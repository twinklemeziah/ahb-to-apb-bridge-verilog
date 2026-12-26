# AHB-to-APB Bridge – RTL Design & Verification

![HDL](https://img.shields.io/badge/HDL-Verilog-purple)
![Protocol](https://img.shields.io/badge/protocol-AMBA%20AHB%20%E2%86%92%20APB-blue)
![Simulator](https://img.shields.io/badge/sim-ModelSim-orange)

Verilog RTL design and simulation of an **AMBA AHB-to-APB protocol bridge** connecting the higher-performance AHB bus to low-bandwidth APB peripheral devices.

---

## Architecture Overview

```mermaid
flowchart LR
    AHB["AHB Master"] <--> SLV["AHB Slave Interface (Address/Control Decode)"]
    SLV <--> FSM["APB Controller FSM"]
    FSM <--> APB["APB Peripherals (PADDR, PSEL, PENABLE, PWRITE, PWDATA, PREADY)"]
```

## Simplified APB Controller FSM

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> SETUP : Valid AHB transfer
    SETUP --> ACCESS : Next clock (assert PENABLE)
    ACCESS --> ACCESS : PREADY == 0 (wait state)
    ACCESS --> IDLE : PREADY == 1 (transfer complete)
```

## Key Signals

| Side | Signals |
| :--- | :--- |
| **AHB** | `HADDR`, `HTRANS`, `HWRITE`, `HWDATA` *(plus clock/reset/ready/rdata)* |
| **APB** | `PADDR`, `PSEL`, `PENABLE`, `PWRITE`, `PWDATA`, `PREADY` |

## Scope of Work

- AMBA AHB and APB protocol study
- Verilog RTL design of AHB slave interface and APB controller logic
- ModelSim simulation focusing on read/write transaction sequencing and APB `SETUP` / `ACCESS` phases

## Repository Structure

```text
ahb-to-apb-bridge-verilog/
├── rtl/            # Verilog source files (.v)
├── tb/             # Testbenches for AHB-to-APB verification
├── sim/            # ModelSim scripts (.do) & exported waveform screenshots
├── docs/           # Interview prep & protocol timing notes
├── LICENSE
└── README.md
```

## Pending Details to Add

- [ ] Verilog RTL source files (`rtl/`)
- [ ] Self-checking testbench (`tb/`) covering read, write, back-to-back, and wait-state transfers
- [ ] Exact FSM state encoding and supported AHB transfer types
- [ ] ModelSim waveform screenshots and verification results

## License

Released under the [MIT License](LICENSE).
