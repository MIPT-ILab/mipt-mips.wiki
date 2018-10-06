_MIPS instructions are grouped by their semantics on this page._

_If you want to get a list of instructions sorted by their opcodes, please check our [C++ code file](https://github.com/MIPT-ILab/mipt-mips/blob/master/simulator/mips/mips_instr.cpp)_

_If you want to see instructions in alphabet order, you may want to use [MIPS IV reference](https://math-atlas.sourceforge.net/devel/assembly/mips-iv.pdf) and [MIPS32 reference](https://ti.tuwien.ac.at/cps/teaching/courses/cavo/files/MIPS32-IS.pdf)_

## Table of Contents ##

- [Instruction format](#instruction-format)
- [ALU](#alu)
  - [Add/subtract](#addsubtract)
  - [Multiplication/division](#multiplicationdivision)
  - [Shifts](#shifts)
  - [Multiplication/division](#multiplicationdivision)
  - [Comparisons](#comparisons)
  - [Logical operations](#logical-operations)
- [Control Flow](#control-flow)
  - [Conditional branches](#conditional-branches)
  - [Likely conditional branches](#likely-conditional-branches-mips-II)
  - [Unconditional jumps](#unconditional-jumps)
  - [Indirect jumps](#indirect-jumps)
  - [Conditional moves](#conditional-moves-mips-iv)
- [Memory](#memory)
  - [Loads](#loads)
  - [Stores](#stores)
  - [Atomics](#atomics-mips-ii)
  - [Prefetch](#prefetch-mips-iv)
  - [Memory Order](#memory-order-mips-ii)
- [Operating system](#operating-system)
  - [Coprocessor 0](#coprocessor-0)
  - [Special instructions](#special-instructions)
  - [Conditional traps](#conditional-traps-mips-ii)

## Instruction format ##

MIPS is a RISC processor, so every instruction has the same length — 32 bits (4 bytes). These bits have different meanings according to their displacement. They can be combined in following groups:

| **Name** | **Size in bits** | **Symbol** | **Used for** |
|:---------|:---------|:-----------|:-------------|
| Opcode   | 6  | `E`        | Specification of instruction |
| Register specifications | 5 | `s`,`t`,`d` | _see below_  |
| Register-immediate  | 5 | `R` | Second part of opcode for RI and CP instructions |
| Shamt    | 5    | `S`        | Constant value for shifts |
| Immediate constant value | 16  | `C`        | Immediate value for arithmetic and logical (AL) operations |
| Address  | 26    | `A`        | Address for jumps and procedure calls |
| Funct    | 6     | `f`        | Second part of opcode for instructions |

|Note: Even 26-bit field is called Address, it is never used for loads and stores! |
|:--------------------------------------------------------------------------------:|

Additionally, in tables below we may specify values explicitly:
  * `0|1` — plain bit values
  * `-` — ignored values

### Register specificators ###

Register specificators are addresses of registers. They provide numbers of registers have source data and where machine should write result of instruction. MIPS supports instructions with up to 3 registers. They are named:

  * s-register _(source)_
  * t-register _(target)_
  * d-register _(destination)_

|Note: `s-` and `t-` registers **do not** correspond to `s0-s7` and `t0-t7` registers described on [MIPS Registers page](MIPS-registers). Here it is just notation|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------:|

Additionally, MIPS RF contains a pair of special registers, `HI` and `LO` which are used to accumulate results of multiplication and division operations. In some cases they are concatenated to 2x size register notated as `[HI, LO]`. 

Address of register consists of 5 bits, so there can be 32 usable logical registers on one core.

### Types of format ###

MIPS supports 5 main types of instruction format: R, I, RI, J, and SPECIAL2

| **Type name** | **Max # of registers** | **Immediate** | **Instruction bits** | **Used for** |
|:--------------|:----------------------------|:-------------------|:---------------------|:-------------|
| R             | 3                           | 5 bits             | `000000ss sssttttt`<br/>`dddddSSS SSffffff` | AL and shift operations on registers |
| RI            | 1                           | 16 bits            | `000001ss sssRRRRR`<br/>`CCCCCCCC CCCCCCCC` |Branches|
| I             | 2                           | 16 bits            | `EEEEEEss sssttttt`<br/>`CCCCCCCC CCCCCCCC` | AL operations with immediate values, load/stores, branches|
| J             | 0                           | 26 bits            | `EEEEEEAA AAAAAAAA`<br/>`AAAAAAAA AAAAAAAA` | Unconditional branches, procedure calls|
| COP0          | 2                           | 5 bits             | `010000RR RRRttttt`<br/>`dddddAAA AAAAAAAA` | Interaction with coprocessor 0 |
| Special2      | 3                           | 5 bits             | `011100ss sssttttt`<br/>`dddddSSS SSffffff` | MIPS32 extenstions |
| Special3      | 3                           | 5 bits             | `011111ss sssttttt`<br/>`dddddSSS SSffffff` | MIPS32 secret instructions |

----
# Reference sheet

### Opcode
| left\right digit | 000        | 001        | 010        | 011         | 100            | 101  | 110   | 111   |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|
| 000              | **_R_**    | **_RI_**   | j          | jal         | beq            | bne  | blez  | bgtz  |
| 001              | addi       | addiu      | slti       | sltiu       | andi           | ori  | xori  | lui   |
| 010              | **_COP0_** | **_COP1_** | **_COP2_** | **_COP1X_** | beql           | bnel | blezl | bgtzl |
| 011              | daddi      | daddiu     | ldl        | ldr         | **_SPECIAL2_** | jalx |       |  **_SPECIAL3_**       |
| 100              | lb         | lh         | lwl        | lw          | lbu            | lhu  | lwr   | lwu   |
| 101              | sb         | sh         | swl        | sw          | sdl            | sdr  | swr   | cache |
| 110              | ll         | lwc1       | lwc2       | pref        | lld            | ldc1 | ldc2  | ld    |
| 111              | sc         | swc1       | swc2       |             | scd            | sdc1 | sdc2  | sd    |

### Functor R type
| left\right digit | 000   | 001   | 010  | 011  | 100     | 101    | 110    | 111    |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|
| 000              | sll   | movci | srl  | sra  | sllv    |        | srlv   | srav   |
| 001              | jr    | jalr  | movz | movn | syscall | break  |        | sync   |
| 010              | mfhi  | mthi  | mflo | mfhi | dsllv   |        | dsrlv  | dsrav  |
| 011              | mult  | multu | div  | divu | dmult   | dmultu | ddiv   | ddivu  |
| 100              | add   | addu  | sub  | subu | and     | or     | xor    | nor    |
| 101              |       |       | slt  | sltu | dadd    | daddu  | dsub   | dsubu  |
| 110              | tge   | tgeu  | tlt  | tltu | teq     |        | tne    |        |
| 111              | dsll  |       | dslr | dsra | dsll32  |        | dsrl32 | dsra32 |

### Functor RI type

| left\right digit | 000    | 001    | 010     | 011   | 100     | 101    | 110    | 111    |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|
| 00               | btlz   | bgez   | bltzl   | bgezl   | sllv  |        |        |        |
| 01               | tgei   | jalr   | tlti    | tltiu   | teqi  |        | tnei   |        |
| 10               | bltzal | bgezal | bltzall | bgezall | dsllv |        |        |        |
| 11               |        |        |         |         |       |        |        | synci  |

### Functor COP0 type

| left\right digit | 000    | 001    | 010     | 011   | 100     | 101    | 110    | 111    |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|
| 00               | mfc0   |        |         |         | mtc0  |        |        |        |
| 01               |        |        |         |         |       |        |        |        |
| 10               | eret   |        |         |         |       |        |        |        |
| 11               |        |        |         |         |       |        |        |        |

### Special2
| left\right digit | 000   | 001   | 010  | 011  | 100     | 101    | 110    | 111    |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|
| 000              | madd  | maddu | mul  |      | msub    | msubu  |        |        |
| 001              |       |       |      |      |         |        |        |        |
| 010              |       |       |      |      |         |        |        |        |
| 011              |       |       |      |      |         |        |        |        |
| 100              | clz   | clo   |      |      | dclz    | dclo   |        |        |
| 101              |       |       |      |      |         |        |        |        |
| 110              |       |       |      |      |         |        |        |        |
| 111              |       |       |      |      |         |        |        | sdbbp  |

----
# ALU

## Add/subtract

All R-type

| **Name** | **Syntax** | **C code** | **Funct** | **Full format** |
|:---------|:--------------------|:-------------------|:-----------------|:----------------|
| add | add $d, $s, $t | d = s + t | 0x20 | `000000ss`<br/>`sssttttt`<br/>`ddddd---`<br/>`--100000` |
| add unsigned | addu $d, $s, $t | d = s + t | 0x21 | `000000ss`<br/>`sssttttt`<br/>`ddddd---`<br/>`--100001` |
| substract | sub $d, $s, $t | d = s - t | 0x22 | `000000ss`<br/>`sssttttt`<br/>`ddddd---`<br/>`--100010` |
| substract unsigned | subu $d, $s, $t | d = s - t | 0x23 | `000000ss`<br/>`sssttttt`<br/>`ddddd---`<br/>`--100011` |

All I-type

| **Name** | **Syntax** | **C code** | **Opcode** | **Full format** |
|:---------|:--------------------|:-------------------|:-----------------|:----------------|
| add immediate | addi $t, $s, C | t = s + C | 0x8 | `001000ss`<br/>`sssttttt`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |
| add immediate unsigned | addiu $t, $s, C | t = s + C | 0x9 | `001001ss`<br/>`sssttttt`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |

## Multiplication/division

All R-type

| **Name** | **Syntax** | **C code** | **Funct** | **Full format** |
|:---------|:--------------------|:-------------------|:-----------------|:----------------|
| multiply | mult $s, $t | [HI, LO] = s * t | 0x18 | `000000ss`<br/>`sssttttt`<br/>`--------`<br/>`--011000` |
| multiply unsigned | multu $s, $t | [HI, LO] = s * t | 0x19 | `000000ss`<br/>`sssttttt`<br/>`--------`<br/>`--011001` |
| divide | div $s, $t | LO = s / t; HI = s % t | 0x1A | `000000ss`<br/>`sssttttt`<br/>`--------`<br/>`--011010` |
| divide unsigned | divu $s, $t | LO = s / t; HI = s % t | 0x1B | `000000ss`<br/>`sssttttt`<br/>`--------`<br/>`--011011` |
| move from HI | mfhi $d | d = HI | 0x10 | `000000--`<br/>`--------`<br/>`ddddd---`<br/>`--010000` |
| move to HI | mthi $s | HI = s | 0x11 | `000000ss`<br/>`sss-----`<br/>`--------`<br/>`--010001` |
| move from LO | mflo $d | d = LO | 0x12 | `000000--`<br/>`--------`<br/>`ddddd---`<br/>`--010010` |
| move to LO | mtlo $s | LO = s |  0x13 | `000000ss`<br/>`sss-----`<br/>`--------`<br/>`--010011` |

Special2 type (MIPS32)

| **Name** | **Syntax** | **C code** | **Funct** | **Full format** |
|:---------|:--------------------|:-------------------|:-----------------|:----------------|
| multiply and add | madd $s, $t | [HI, LO] += s * t | 0x00 | `011100ss`<br/>`sssttttt`<br/>`--------`<br/>`--000000` |
| multiply and add unsigned | maddu $s, $t | [HI, LO] += s * t | 0x01 | `011100ss`<br/>`sssttttt`<br/>`--------`<br/>`--000000` |
| multiply to low | mul $d, $s, $t | d = s * t | 0x02 | `011100ss`<br/>`sssttttt`<br/>`ddddd---`<br/>`--000010` |
| multiply and sub | msub $s, $t | [HI, LO] -= s * t | 0x04 | `011100ss`<br/>`sssttttt`<br/>`--------`<br/>`--000100` |
| multiply and sub unsigned | msubu $s, $t | [HI, LO] -= s * t | 0x05 | `011100ss`<br/>`sssttttt`<br/>`--------`<br/>`--000101` |


## Shifts
All R-type

| **Name** | **Syntax** | **C code** | **Funct** | **Full format** |
|:---------|:--------------------|:-------------------|:-----------------|:----------------|
| shift left logical immediate | sll $d, $t, S | d = t << S | 0x0 | `000000--`<br/>`---ttttt`<br/>`dddddSSS`<br/>`SS000000` |
| shift right logical immediate | srl $d, $t, S | d = t >> S | 0x2 | `000000--`<br/>`---ttttt`<br/>`dddddSSS`<br/>`SS000010` |
| shift right arithmetic immediate | sra $d, $t, S | d = (int32)t >> S | 0x3 | `000000--`<br/>`---ttttt`<br/>`dddddSSS`<br/>`SS000011` |
| shift left logical | sllv $d, $t, $s | d = t << s | 0x4 | `000000ss`<br/>`sssttttt`<br/>`ddddd---`<br/>`--000100` |
| shift right logical | srlv $d, $t, $s | d = t >> s |  0x6 | `000000ss`<br/>`sssttttt`<br/>`ddddd---`<br/>`--000110` |
| shift right arithmetic | srav $d, $t, $s | d = (int32)t >> s | 0x7 | `000000ss`<br/>`sssttttt`<br/>`ddddd---`<br/>`--000111` |

## Comparisons

All R-type

| **Name** | **Syntax** | **C code** | **Funct** | **Full format** |
|:---------|:--------------------|:-------------------|:-----------------|:----------------|
| set on less than | slt $d, $s, $t | d = (s < t) | 0x2A | `000000ss`<br/>`sssttttt`<br/>`ddddd---`<br/>`--101010` |
| set on<br/>less than<br/>unsigned | sltu $d, $s, $t | d = (s < t) | 0x2B | `000000ss`<br/>`sssttttt`<br/>`ddddd---`<br/>`--101011` |

All I-type

| **Name** | **Syntax** | **C code** | **Opcode** | **Full format** |
|:---------|:--------------------|:-------------------|:-----------------|:----------------|
| set on<br/>less than<br/>immediate | slti $s, $t, C | t = (s < C) | 0xA | `001010ss`<br/>`sssttttt`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |
| set on<br/>less than<br/>immediate unsigned | sltiu $s, $t, C | t = (s < C) | 0xB | `001011ss`<br/>`sssttttt`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |

## Logical operations

All R-type

| **Name** | **Syntax** | **C code** | **Funct** | **Full format** |
|:---------|:--------------------|:-------------------|:-----------------|:----------------|
| and | and $d, $t, $s | d = s & t | 0x24 | `000000ss`<br/>`sssttttt`<br/>`ddddd---`<br/>`--100100` |
| or | or $d, $t, $s | d = s l t | 0x25 | `000000ss`<br/>`sssttttt`<br/>`ddddd---`<br/>`--100101` |
| xor | xor $d, $t, $s | d = s ^ t | 0x26 | `000000ss`<br/>`sssttttt`<br/>`ddddd---`<br/>`--100110` |
| nor | nor $d, $t, $s | d = ~ (s l t) | 0x27 | `000000ss`<br/>`sssttttt`<br/>`ddddd---`<br/>`--100111` |

All I-type

| **Name** | **Syntax** | **C code** | **Opcode** | **Full format** |
|:---------|:--------------------|:-------------------|:-----------------|:----------------|
| and with immediate | andi $s, $t, C | t = s & C | 0xC | `001100ss`<br/>`sssttttt`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |
| or with immediate | ori $s, $t, C | t = s l C | 0xD | `001101ss`<br/>`sssttttt`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |
| xor with immediate | xori $s, $t, C | t = s ^ C | 0xE | `001110ss`<br/>`sssttttt`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |
| load upper immediate | lui $t, C | t = C << 16 | 0xF | `001111--`<br/>`---ttttt`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |

----
# Control Flow

## Conditional branches

All I-type

| **Name** | **Syntax** | **PC advance** | **Opcode** | **Full format** |
|:---------|:--------------------|:---------------|:---------|:-----------------|
| branch on equal | beq $s, $t, C | PC += 4;<br/> if (s == t)<br/> PC += (C << 2) | 0x4 | `000100ss`<br/>`sssttttt`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |
| branch on not equal | bne $s, $t, C | PC += 4;<br/> if (s != t)<br/> PC += (C << 2) | 0x5 | `000101ss`<br/>`sssttttt`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |
| branch less than<br/>or equal than zero | blez $s, C | PC += 4;<br/> if (s <= 0)<br/> PC += (C << 2) | 0x6 | `000110ss`<br/>`sss-----`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |
| branch greater than zero | bgtz $s, C | PC += 4;<br/> if (s > 0)<br/> PC += (C << 2) | 0x7 | `000111ss`<br/>`sss-----`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |

All RI-type

| **Name** | **Syntax** | **PC advance** | **REGIMM** | **Full format** |
|:---------|:--------------------|:---------------|:---------|:-----------------|
| branch on less than zero | bltz $s, C | PC += 4;<br/> if (s < 0)<br/> PC += (C << 2); | 0x0 | `000001ss`<br/>`sss00000`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |
| branch on greater than<br/>or equal to zero | bgez $s, C | PC += 4;<br/> if (s >= 0)<br/> PC += (C << 2); | 0x1 | `000001ss`<br/>`sss00001`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |
| branch on less than<br/>zero and link | bltzal $s, C | PC += 4;<br/> if (s < 0)<br/> PC += (C << 2); | 0x10 | `000001ss`<br/>`sss10000`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |
| branch on greater than<br/>or equal to zero and link | bgezal $s, C | PC += 4;<br/> if (s >= 0)<br/> PC += (C << 2); | 0x11 | `000001ss`<br/>`sss10001`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |

## Likely conditional branches (MIPS II)

_These branches may be assumed as taken by branch prediction unit_

All I-type

| **Name** | **Syntax** | **PC advance** | **Opcode** | **Full format** |
|:---------|:--------------------|:---------------|:---------|:-----------------|
| branch on equal likely | beql $s, $t, C | PC += 4;<br/> if (s == t)<br/> PC += (C << 2) | 0x14 | `010100ss`<br/>`sssttttt`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |
| branch on<br/>not equal likely | bnel $s, $t, C | PC += 4;<br/> if (s != t)<br/> PC += (C << 2) | 0x15 | `010101ss`<br/>`sssttttt`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |
| branch less than<br/>or equal than zero likely | blezl $s, C | PC += 4;<br/> if (s <= 0)<br/> PC += (C << 2) | 0x16 | `010110ss`<br/>`sss-----`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |
| branch greater<br/>than zero likely | bgtzl $s, C | PC += 4;<br/> if (s > 0)<br/> PC += (C << 2) | 0x17 | `010111ss`<br/>`sss-----`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |

All RI-type

| **Name** | **Syntax** | **PC advance** | **REGIMM** | **Full format** |
|:---------|:--------------------|:---------------|:---------|:-----------------|
| branch on less<br/>than zero likely | bltzl $s, C | PC += 4;<br/> if (s < 0)<br/> PC += (C << 2); | 0x2 | `000001ss`<br/>`sss00010`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |
| branch on greater than<br/>or equal to zero likely | bgezl $s, C | PC += 4;<br/> if (s >= 0)<br/> PC += (C << 2); | 0x3 | `000001ss`<br/>`sss00011`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |
| branch on less than<br/>zero and link likely | bltzall $s, C | PC += 4;<br/> if (s < 0)<br/> PC += (C << 2); | 0x12 | `000001ss`<br/>`sss10010`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |
| branch on greater than<br/>or equal to zero and link likely | bgezall $s, C | PC += 4;<br/> if (s >= 0)<br/> PC += (C << 2); | 0x13 | `000001ss`<br/>`sss10011`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |

## Unconditional jumps

All J-type

| **Name** | **Syntax** | **C code** | **PC advance** | **Opcode** | **Full format** |
|:---------|:--------------------|:-------------------|:---------|:---------|:-----------------|
| jump | j A | | PC = (PC & 0xf0000000) l (A << 2) | 0x2 | `000010AA`<br/>`AAAAAAAA`<br/>`AAAAAAAA`<br/>`AAAAAAAA` |
| jump and link | jal A | ra = PC + 4 | PC = (PC & 0xf0000000) l (A << 2) | 0x3 | `000011AA`<br/>`AAAAAAAA`<br/>`AAAAAAAA`<br/>`AAAAAAAA` |

## Indirect jumps

All R-type

| **Name** | **Syntax** | **C code** | **PC advance** | **Funct** | **Full format** |
|:---------|:--------------------|:-------------------|:---------|:---------|:-----------------|
| jump register | jr $s | | PC = s | 0x8 | `000000ss`<br/>`sss-----`<br/>`--------`<br/>`--001000` |
| jump register and link | jalr $s, $d | d = PC + 4 | PC = s | 0x9 | `000000ss`<br/>`sss-----`<br/>`ddddd---`<br/>`--001001` |

## Conditional moves (MIPS IV)

All R-type

| **Name** | **Syntax** | **C code** | **Funct** | **Full format** |
|:---------|:--------------------|:-------------------|:-----------------|:----------------|
| move if zero | movz $d, $s, $t | if (t == 0) d = s | 0xA | `000000ss`<br/>`sssttttt`<br/>`ddddd---`<br/>`--001010` |
| move if not zero | movn $d, $s, $t | if (t != 0) d = s | 0xB | `000000ss`<br/>`sssttttt`<br/>`ddddd---`<br/>`--001011` |

----
# Memory

**All I-type unless noted otherwise**

## Loads

| **Name** | **Syntax** | **C code** | **Opcode** | **Full format** |
|:---------|:--------------------|:-------------------|:---------|:-----------------|
| load byte | lb $t, C($s) | `t = *(int8*)(s + C)`| 0x20 | `100000ss`<br/>`sssttttt`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |
| load half word | lh $t, C($s) | `t = *(int16*)(s + C)` | 0x21 | `100001ss`<br/>`sssttttt`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |
| load word left | lwl $t, C($s) | — | 0x22 | `100010ss`<br/>`sssttttt`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |
| load word | lw $t, C($s) | `t = *(int32*)(s + C)` | 0x23 | `100011ss`<br/>`sssttttt`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |
| load byte unsigned | lbu $t, C($s) | `t = *(uint8*)(s + C)` | 0x24 | `100100ss`<br/>`sssttttt`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |
| load half word unsigned | lhu $t, C($s) | `t = *(uint16*)(s + C)` | 0x25 | `100101ss`<br/>`sssttttt`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |
| load word right | lwr $t, C($s) | — | 0x26 | `100010ss`<br/>`sssttttt`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |

## Stores

| **Name** | **Syntax** | **C code** | **Opcode** | **Full format** |
|:---------|:--------------------|:-------------------|:---------------|:----------------|
| store byte | sb $t, C($s) | `*(uint8*)(s + C) = (t & 0xff)` | 0x28 | `101000ss`<br/>`sssttttt`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |
| store half | sh $t, C($s) | `*(uint16*)(s + C) = (t & 0xffff)` | 0x29 | `101000ss`<br/>`sssttttt`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |
| store word<br/>left | swl $t, C($s) | — | 0x2A | `101010ss`<br/>`sssttttt`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |
| store word | sw $t, C($s) | `*(uint32*)(s + C) = t` | 0x2B | `101011ss`<br/>`sssttttt`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |
| store word<br/>right | swr $t, C($s) | — | 0x2E | `101110ss`<br/>`sssttttt`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |

## Atomics (MIPS II)

| **Name** | **Syntax** | **C code** | **Opcode** | **Full format** |
|:---------|:--------------------|:-------------------|:---------------|:----------------|
| load linked word | ll $t, C($s) | — | 0x30 | `110000ss`<br/>`sssttttt`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |
| store conditional | sc $t, C($s) | — | 0x38 | `111000ss`<br/>`sssttttt`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |

## Prefetch (MIPS IV)

| **Name** | **Syntax** | **C code** | **Opcode** | **Full format** |
|:---------|:--------------------|:-------------------|:---------------|:----------------|
| prefetch | pref H, C($s) | — | 0x33 | `110011ss`<br/>`sssHHHHH`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |

## Memory Order (MIPS II)

*R-type*

| **Name** | **Syntax** | **C code** | **Funct** | **Full format** |
|:---------|:--------------------|:-------------------|:---------------|:----------------|
| syncronization barrier | sync | — | 0xF | `000000--`<br/>`--------`<br/>`-----000`<br/>`00001111` |

----
# Operating system

## Coprocessor 0

All COP0-type

| **Name** | **Syntax** | **C code** | **Functor** | **Full format** |
|:---------|:--------------------|:---------|:-----------------|:----------------|
| move to CP0   | mtc0 rt, rd | CP0[rd] = rt | 0x00 | `01000000`<br/>`000ttttt`<br/>`ddddd---`<br/>`--------` |
| move from CP0 | mfc0 rt, rd | rd = CP0[rt] | 0x04 | `01000000`<br/>`100ttttt`<br/>`ddddd---`<br/>`--------` |
| exception return | eret | PC = CP0[EPC];<br/>EXL = 0 | 0x10 | `01000010`<br/>`0000000`<br/>`00000000`<br/>`00011000` |

## Special instructions

| **Name** | **Syntax** | **PC advance** | **T** | **Opcode/Funct** | **Full format** |
|:---------|:--------------------|:---------------|:---------|:-----------------|:----------------|
| system call | syscall | PC += 4 | R | 0xC | `000000--`<br/>`--------`<br/>`--------`<br/>`--001100` |
| breakpoint | break | PC += 4 | R | 0xD | `000000--`<br/>`--------`<br/>`--------`<br/>`--001101` |

## Conditional traps (MIPS II)

All R-type

| **Name** | **Syntax** | **C++ code** | **Funct** | **Full format** |
|:---------|:--------------------|:-------------------|:-----------------|:----------------|
| trap on<br/>greater or equal | tge $s, $t | if (s >= t) throw | 0x30 | `000000ss`<br/>`sssttttt`<br/>`--------`<br/>`--110000` |
| trap on<br/>greater or equal<br/>unsigned | tgeu $s, $t | if (s >= t) throw | 0x31 | `000000ss`<br/>`sssttttt`<br/>`--------`<br/>`--110001` |
| trap on less than | tlt $s, $t | if (s < t) throw | 0x32 | `000000ss`<br/>`sssttttt`<br/>`--------`<br/>`--110010` |
| trap on<br/>less than<br/>unsigned | tltu $s, $t | if (s < t) throw | 0x33 | `000000ss`<br/>`sssttttt`<br/>`--------`<br/>`--110011` |
| trap on equal | teq $s, $t | if (s == t) throw | 0x34 | `000000ss`<br/>`sssttttt`<br/>`--------`<br/>`--110100` |
| trap on not equal | tne $s, $t | if (s != t) throw | 0x36 | `000000ss`<br/>`sssttttt`<br/>`--------`<br/>`--110110` |

All RI-type

| **Name** | **Syntax** | **C++ code** | **REGIMM** | **Full format** |
|:---------|:--------------------|:-------------------|:-----------------|:----------------|
| trap on greater than<br/>or equal immediate unsigned | tgei $s, C | if (s >= C) throw | 0x8 | `000001ss`<br/>`sss01000`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |
| trap on greater than<br/>or equal immediate unsigned | tgeiu $s, C | if (s >= C) throw | 0x9 | `000001ss`<br/>`sss01001`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |
| trap on less<br/>than immediate | tlti $s, C | if (s < C) throw | 0xA | `000001ss`<br/>`sss01010`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |
| trap on less<br/>than immediate unsigned | tltiu $s, C | if (s < C) throw | 0xB | `000001ss`<br/>`sss01011`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |
| trap on equal to immediate | teqi $s, C | if (s == C) throw | 0xC | `000001ss`<br/>`sss01100`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |
| trap on not equal to immediate | tnei $s, C | if (s != C) throw | 0xE | `000001ss`<br/>`sss01110`<br/>`CCCCCCCC`<br/>`CCCCCCCC` |
