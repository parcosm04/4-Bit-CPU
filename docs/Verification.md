# Multicycle verification

This trace is based on manual Logisim testing. Reset to PC 0 with FETCH active. Count rising edges after reset. Each row spans fetch, decode and execute, in that order. Read the JUMP signal just before the execute edge and the program counter just after it.

| Clock edges | ROM address | Instruction | PC after fetch | PC after execute | Check |
| --- | --- | --- | --- | --- | --- |
| 1–3 | 0 | LDA 5 | 1 | 1 | A = 0101 |
| 4–6 | 1 | LDB 15 | 2 | 2 | B = 1111 |
| 7–9 | 2 | ADD | 3 | 3 | Result 0100, Carry = 1 |
| 10–12 | 3 | OUT | 4 | 4 | REG_OUT = 0100 |
| 13–15 | 4 | JC 6 | 5 | 6 | Skip address 5 |
| 16–18 | 6 | LDB 5 | 7 | 7 | B = 0101 |
| 19–21 | 7 | SUB | 8 | 8 | Result 0000, Zero = 1 |
| 22–24 | 8 | JZ 10 | 9 | 10 | Skip address 9 |
| 25–27 | 10 | AND | 11 | 11 | Result 0101 |
| 28–30 | 11 | OR | 12 | 12 | Result 0101 |
| 31–33 | 12 | XOR | 13 | 13 | Result 0000, Zero = 1 |
| 34–36 | 13 | NOT | 14 | 14 | Result 1010, Negative = 1 |
| 37–39 | 14 | JN 15 | 15 | 15 | Check JUMP during execute |
| 40–42 | 15 | JMP 0 | 0 | 0 | Check JUMP during execute |

## What this test establishes

The program executes 14 instructions over 42 cycles. JC and JZ change the next fetch address. For JN 15 and JMP 0, the target matches the sequential address because the four-bit PC wraps from 15 to 0. The PC trace alone cannot establish whether those jumps worked.

## Additional tests to run

- Change JN 15 to JN 2 and JMP 0 to JMP 3 in separate runs. Confirm the next fetch uses the selected target.
- Repeat conditional branches with their flags clear to check fall-through.
- Try A = 5 and B = 3 to distinguish AND (1), OR (7) and XOR (6).
