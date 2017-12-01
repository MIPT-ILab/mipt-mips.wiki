Unfortunately, MIPT-MIPS supports reduced subset of [MIPS instructions](MIPS-Instruction-Set) at the moment.

The list of **unsupported** instructions goes first as it may be more important. If instruction is not listed as supported or unsupported, it is not supported.

## Unsupported Instructions

### Multiplication/Division [(#21)](https://github.com/MIPT-ILab/mipt-mips/issues/21)

* `mult`
* `multu`
* `div`
* `divu`
* `mthi`
* `mtlo`
* `mfhi`
* `mflo`

### REGIMM branches and traps [(#93)](https://github.com/MIPT-ILab/mipt-mips/issues/93)

* `bltz`
* `bgez`
* `bltzal`
* `bgezal`
* `bltzl`
* `bgezl`
* `bltzall`
* `bgezall`
* `tgei`
* `tgeiu`
* `tlti`
* `tltiu`

### Unaligned memory access [(#132)](https://github.com/MIPT-ILab/mipt-mips/issues/132)

* `lwl`
* `lwr`
* `swl`
* `swr`

### MIPS32 bit counts [(#137)](https://github.com/MIPT-ILab/mipt-mips/issues/137)

* `clo`
* `clz`

### MIPS IV conditional moves [(#92)](https://github.com/MIPT-ILab/mipt-mips/issues/92)

* `movn`
* `movz`

### System call [(#122)](https://github.com/MIPT-ILab/mipt-mips/issues/122)

* `syscall`
* `break`

### Double word arithmetic instructions [(#214)](https://github.com/MIPT-ILab/mipt-mips/issues/214)

* `dadd`
* `daddi`
* `daddiu`
* `daddu`
* `ddiv`
* `ddivu`
* `dmult`
* `dmultu`
* `dsll`
* `dsllv`
* `dsll32`
* `dsra`
* `dsra32`
* `dsrav`
* `dsrl`
* `dsrl32`
* `dsrlv`
* `dsub`
* `dsubu`

### Double word memory instructions [(#215)](https://github.com/MIPT-ILab/mipt-mips/issues/215)

* `ld`
* `ldl`
* `ldr`
* `lwu`
* `sd`
* `sdl`
* `sdr`

### Atomic operations
* `ll`
* `lld`
* `sc`
* `scd`

### MIPS IV Prefetches [(#235)](https://github.com/MIPT-ILab/mipt-mips/issues/235)

* `pref`

## Partially supported instructions

### MIPS II conditional traps [(#130)](https://github.com/MIPT-ILab/mipt-mips/issues/130)

_These instructions don't cause actual traps now, they print a message to the screen_
* `tge`
* `tgeu`
* `tlt`
* `tltu`
* `teq`
* `tne`

### MIPS II likely branches [(#91)](https://github.com/MIPT-ILab/mipt-mips/issues/91)

_These branches operate as usual branches, but they don't provide any hint to BPU_
* `beql`
* `bnel`
* `blezl`
* `bgtzl`

## Supported Instructions

* `add`
* `addi`
* `addiu`
* `addu`
* `and`
* `andi`
* `beq`
* `bgtz`
* `blez`
* `bne`
* `j`
* `jal`
* `jalr`
* `jr`
* `lb`
* `lbu`
* `lh`
* `lhu`
* `lui`
* `lw`
* `nor`
* `or`
* `ori`
* `sb`
* `sh`
* `sll`
* `sllv`
* `slt`
* `slti`
* `sltiu`
* `sltu`
* `sra`
* `srav`
* `srl`
* `srlv`
* `sub`
* `subu`
* `sw`
* `xor`
* `xori`