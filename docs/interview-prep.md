# Interview Preparation — AHB-to-APB Bridge

## Elevator Pitch

> "I worked on an AHB-to-APB bridge using Verilog RTL as part of my VLSI learning. The purpose of the bridge is to interface the higher-performance AHB bus with APB-based peripheral devices. My work involved understanding the AMBA protocols, developing the AHB slave and APB controller logic, and simulating the design in ModelSim. I focused on transaction sequencing and verification of the APB setup and access phases."

## Key Questions to Prepare

1. What is AMBA and why is a bridge required between AHB and APB?
2. How does pipelined AHB differ from two-phase APB (`SETUP` / `ACCESS`)?
3. What is the purpose of `PREADY` and APB wait states?
4. Blocking (`=`) vs. non-blocking (`<=`) assignments in Verilog?
5. How do you verify a bridge in ModelSim (read, write, back-to-back, wait states)?
6. Synchronous vs. asynchronous reset/logic tradeoffs?
