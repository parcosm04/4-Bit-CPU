# Instruction set

Each ROM address holds one 8-bit instruction. Bits 7–4 select the operation. Bits 3–0 contain a 4-bit immediate or an absolute ROM address. The examples use zero for unused bits.

| Opcode | Mnemonic | Example byte | Operation |
| --- | --- | --- | --- |
| 0000 | NOP | 00000000 | Continue without a data or flag update |
| 0001 | LDA 5 | 00010101 | Load 5 into A |
| 0010 | LDB 15 | 00101111 | Load 15 into B |
| 0011 | ADD | 00110000 | Compute A + B |
| 0100 | SUB | 01000000 | Compute A − B |
| 0101 | AND | 01010000 | Compute bitwise A AND B |
| 0110 | OR | 01100000 | Compute bitwise A OR B |
| 0111 | XOR | 01110000 | Compute bitwise A XOR B |
| 1000 | NOT | 10000000 | Invert the four bits of A |
| 1001 | OUT | 10010000 | Latch the ALU output in REG_OUT |
| 1010 | JMP 0 | 10100000 | Jump unconditionally to address 0 |
| 1011 | JZ 10 | 10111010 | Jump to address 10 if Zero is set |
| 1100 | JC 6 | 11000110 | Jump to address 6 if Carry is set |
| 1101 | JN 15 | 11011111 | Jump to address 15 if Negative is set |

The ALU instructions leave A and B unchanged. Zero indicates a four-bit result of 0000. Negative copies the high bit of the result. For addition, Carry records the fifth bit. Branches use the stored flags.

Opcodes 1110 and 1111 are outside this documented set. The [simulation trace](Verification.md) shows the tested instruction sequence.
