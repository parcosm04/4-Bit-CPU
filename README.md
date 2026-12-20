# 4-bit hardwired CPU

I built two versions of a 4-bit processor in Logisim to see how the same instructions run under different clocking schemes. The first completes each instruction in one cycle. The second uses separate fetch, decode and execute cycles.

This repository documents the designs and a simulation trace. The editable Logisim circuits are not included in this snapshot.

[Instruction set](docs/Instruction_Set.md) · [42-cycle verification trace](docs/Verification.md)

## What changes between designs?

| Feature | Single-cycle | Multicycle |
| --- | --- | --- |
| Cycles per instruction | 1 | 3 |
| Instruction source during execution | ROM output | 8-bit instruction register |
| Control | Combinational decoding | Decoder and stage controller |
| Clock cycles for LDA, LDB, ADD | 3 | 9 |

Cycle counts alone cannot establish which design runs faster. That comparison also requires the clock period of each implementation.

## Single-cycle circuit

![Single-cycle CPU schematic in Logisim](images/Single_Cycle_CPU.png)

## Multicycle circuit

![Multicycle CPU schematic in Logisim](images/Multicycle_CPU.png)

During fetch, the instruction register captures the ROM output and the 4-bit program counter advances. The decoder reads the stored instruction. During execute, the controller enables the selected register writes or redirects the program counter for a taken branch.

## Instruction format

The 16 × 8-bit ROM holds 16 instructions. Bits 7 through 4 select the operation. Bits 3 through 0 hold an immediate value or jump address when needed. For example, `0001 0101` loads decimal 5 into register A.

| Group | Instructions |
| --- | --- |
| Load and output | LDA, LDB, OUT |
| Arithmetic | ADD, SUB |
| Logic | AND, OR, XOR, NOT |
| Branches | JMP, JZ, JC, JN |
| No operation | NOP |

## Multicycle simulation trace

The following example comes from stepping the processor through the first five instructions of a test program.

| ROM address | Instruction | State after execution |
| --- | --- | --- |
| 0 | LDA 5 | A = 0101 |
| 1 | LDB 15 | B = 1111 |
| 2 | ADD | ALU result = 0100, Carry = 1 |
| 3 | OUT | Output register = 0100 |
| 4 | JC 6 | PC = 6, skipping address 5 |

The sum of 5 and 15 is 20, or `10100` in binary. The low four bits represent 4. The carry flag stores the fifth bit. The conditional jump reads the stored flag, so it can use the result of the earlier addition even after OUT executes.

## Next experiment

Explore how a pipelined version would handle a branch that depends on a preceding arithmetic instruction.

**Author** Pankaj Pandit
