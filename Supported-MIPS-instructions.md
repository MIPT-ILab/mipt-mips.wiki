Unfortunately, MIPT-MIPS supports reduced subset of [MIPS instructions](MIPS-Instruction-Set) at the moment.

The list of **unsupported** instructions goes first as it may be more important. If instruction is not listed as supported or unsupported, it is not supported.

## Unsupported Instructions

### Accumulating multiplication [(#282)](https://github.com/MIPT-ILab/mipt-mips/issues/282)

* `msub`
* `msubu`

### Unaligned memory access [(#132)](https://github.com/MIPT-ILab/mipt-mips/issues/132)

* `lwl`
* `lwr`
* `swl`
* `swr`

### System call [(#122)](https://github.com/MIPT-ILab/mipt-mips/issues/122)

* `syscall`
* `break`
* `sdbbp`

### Double word arithmetic instructions [(#214)](https://github.com/MIPT-ILab/mipt-mips/issues/214)

* `dadd`
* `daddi`
* `daddiu`
* `daddu`
* `dclo`
* `dclz`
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
* `lld`
* `lwu`
* `scd`
* `sd`
* `sdl`
* `sdr`

### MIPS IV Prefetches [(#235)](https://github.com/MIPT-ILab/mipt-mips/issues/235)

* `pref`

### Cache control

* `cache`
* `sync`
* `synci`

## Partially supported instructions

### MIPS II conditional traps [(#130)](https://github.com/MIPT-ILab/mipt-mips/issues/130)

_These instructions don't cause actual traps now, they print a message to the screen_
* `teq`
* `teqi`
* `tge`
* `tgei`
* `tgeiu`
* `tgeu`
* `tlt`
* `tlti`
* `tltiu`
* `tltu`
* `tne`
* `tnei`

### MIPS II likely branches [(#91)](https://github.com/MIPT-ILab/mipt-mips/issues/91)

_These branches operate as usual branches, but they don't provide any hint to BPU_
* `beql`
* `bgezl`
* `bgezall`
* `bgtzl`
* `blezl`
* `bltzl`
* `bltzall`
* `bnel`

### Atomic operations
_No atomicity warranty provided_
* `ll`
* `sc`

## Supported Instructions

* `add`
* `addi`
* `addiu`
* `addu`
* `and`
* `andi`
* `beq`
* `bgez`
* `bgezal`
* `bgtz`
* `blez`
* `bltz`
* `bltzal`
* `bne`
* `clo`
* `clz`
* `div`
* `divu`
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
* `madd`
* `maddu`
* `mfhi`
* `mflo`
* `movn`
* `movz`
* `mthi`
* `mtlo`
* `mul`
* `mult`
* `multu`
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