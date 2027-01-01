# RISC-V-with-3-stage-pipeline
3-stage pipelined RISC-V processor in Verilog, simulated and implemented in Vivado.

## Pipeline stages
1. **Instruction Fetch (IF):** fetches the instruction and updates the PC
2. **Instruction Decode (ID):** decodes the instruction and reads the registers
3. **Execute / Write Back (EX/WB):** runs the ALU operation and writes the result

## Features
- R-type and I-type ALU instructions
- Pipeline registers between stages
- Data forwarding for back-to-back dependent instructions

## Test program

| Instruction | Result |
|---|---|
| `addi x2, x1, 5` | x2 = 5 |
| `addi x3, x2, 3` | x3 = 8 |
| `add x4, x2, x3` | x4 = 13 |
| `sub x5, x3, x2` | x5 = 3 |
| `and x6, x4, x5` | x6 = 1 |

Each instruction after the first uses an earlier result, so this also tests forwarding.

### Simulation waveform
![Waveform](results/waveform.png)

### RTL schematic
![Schematic](results/schematic.png)

### Resource utilization
![Utilization](results/utilization.png)

### Timing summary
![Timing](results/timing.png)

### Power
![Power](results/power.png)
## Future work
- Load, store and branch instructions
- Deeper pipeline
