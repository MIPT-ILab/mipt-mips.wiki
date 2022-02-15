MIPT-V is an educational project, so we always want to teach most modern technologies and tools. However, they often contain bugs or some features are not implemented. That's why we report them in our nearest convenience.

## Compiler and tools bugs reported

### LLVM

All bugs are found and reported by Pavel Kryukov, unless mentioned otherwise.

* Clang++ bugs:
  * **[`PR 36284`](https://bugs.llvm.org/show_bug.cgi?id=36284)** — False positive detection of unneeded declaration
 for user-defined literals used inside class templates. Bug observed by [Aleksandr Misevich](https://github.com/alex19999) while debugging ~~[MIPT-MIPS/#276](https://github.com/MIPT-ILab/mipt-mips/pull/276)~~
* libc++ bugs:
  * ~~**[`PR 35054`](https://bugs.llvm.org/show_bug.cgi?id=35054)**~~ ­— missing 'noexcept' specifier for `string_view` literals ([check-in](https://github.com/llvm-mirror/libcxx/commit/66db4e4fdd315ccff2c8bf21630f967a75f20aaf))
* Static Analyzer false positives and UX enhancements:
  * ~~**[`PR 36283`](https://bugs.llvm.org/show_bug.cgi?id=36283)**~~ — False positive dead code detection for C++17 structured binding
  * **[`PR 45514`](https://bugs.llvm.org/show_bug.cgi?id=45514)** —  NewDeleteLeaks reports false positive with shared_ptr
* Clang-Tidy false positives and UX enhancements:
  * ~~**[`PR 35457`](https://bugs.llvm.org/show_bug.cgi?id=35457)**~~ — „possible exception“ in constant expression
  * ~~**[`PR 36963`](https://bugs.llvm.org/show_bug.cgi?id=36963)**~~ — bitwise assignment operators (`&=, |=, ^=, <<=, >>=`) should be analyzed
  * ~~**[`PR 36961`](https://bugs.llvm.org/show_bug.cgi?id=36961)**~~ — do not blame `1u << 2` for containing a signed integer literal.
  * ~~**[`PR 39770`](https://bugs.llvm.org/show_bug.cgi?id=39770)**~~ — fuchsia-multiple-inheritance should not warn on class forward declaration.
  * **[`PR 40599`](https://bugs.llvm.org/show_bug.cgi?id=40599)** — do not try to reinvent a constexpr version of `#define COMMA ,`.
  * **[`PR 40600`](https://bugs.llvm.org/show_bug.cgi?id=40600)** — do not try to reinvent a constexpr version of `#define STRING(x) # x`.
  * **[`PR 40601`](https://bugs.llvm.org/show_bug.cgi?id=40601)** — support regexp for NOLINT statements.
  * ~~**[`PR 40604`](https://bugs.llvm.org/show_bug.cgi?id=40604)**~~ — `int main()` cannot have `std::array` as an argument.
  * ~~**[`PR 40633`](https://bugs.llvm.org/show_bug.cgi?id=40633)**~~ — `std::string` is not a magic number.
  * ~~**[`PR 40640`](https://bugs.llvm.org/show_bug.cgi?id=40640)**~~ — template instantiations should not expose enums as 'magic numbers'.
  * **[`PR 43109`](https://bugs.llvm.org/show_bug.cgi?id=43109)** — do not warn about ODR violation for constexpr template variable.
  * **[`PR 44031`](https://bugs.llvm.org/show_bug.cgi?id=44031)** — fuchsia-multiple-inheritance should not warn on template class instantiation.
  * **[`PR 44065`](https://bugs.llvm.org/show_bug.cgi?id=44065)** — cplusplus.NewDeleteLeaks should not report on system headers
  * ~~**[`PR 44229`](https://bugs.llvm.org/show_bug.cgi?id=44229)**~~ — bugprone-branch-clone false positive with template functions and constexpr
  * ~~**[`PR 44816`](https://bugs.llvm.org/show_bug.cgi?id=44816)**~~ — bugprone-infinite-loop false positive with CATCH2
  * **[`PR 44977`](https://bugs.llvm.org/show_bug.cgi?id=44977)** — hicpp-signed-bitwise.IgnorePositiveIntegerLiterals should be recursive
  * **[`PR 45046`](https://bugs.llvm.org/show_bug.cgi?id=45046)** — hicpp-signed-bitwise false positive with byte swapping code
  * **[`PR 45507`](https://bugs.llvm.org/show_bug.cgi?id=45507)** — readability-simplify-boolean-expr should not trigger on if statement with initializer
  * ~~**[`PR 46235`](https://bugs.llvm.org/show_bug.cgi?id=46235)**~~ — hicpp-use-nullptr does not make sense with spaceship operator
### Visual Studio

 * **[`Bug 225040`](https://developercommunity.visualstudio.com/content/problem/225040/c4293-false-positive-on-unreacheable-code.html)** — False positive on UB right shifting in unreachable code.
 * ~~**[`Bug 451137`](https://developercommunity.visualstudio.com/content/problem/451137/internal-compiler-errow-while-referencing-template.html)**~~ — internal compiler error while referencing template variable
 * ~~**[`Bug 457095`](https://developercommunity.visualstudio.com/content/problem/457095/cannot-bind-temporary-int-object-to-an-rvalue-refe.html)**~~ — cannot bind temporary int object to an rvalue reference
 * ~~**[`Bug 457098`](https://developercommunity.visualstudio.com/content/problem/457098/extern-template-instantiation-does-not-work-for-vi.html)**~~ — extern template instantiation does not work for virtual functions
 * ~~**[`Bug 833637`](https://developercommunity.visualstudio.com/content/problem/833637/wrong-compilation-for-ones-right-shift.html)**~~ — ones-propagating right shift is optimized incorrectly. Firstly observed by [Maxim Davydov](https://github.com/M-ximus) in ~~[MIPT-MIPS/#1143](https://github.com/MIPT-ILab/mipt-mips/pull/1143)~~
 * ~~**[`Bug 846216`](https://developercommunity.visualstudio.com/content/problem/846216/false-positive-c4297-for-constructor.html)** — false positive warning C4297 for constructor~~ _not a bug_
 * ~~**[`Bug 1662465`](https://developercommunity.visualstudio.com/t/w4100-with-concept-parameter/1662465)**~~ — W4100 with concept parameter

### LGTM.com/CodeQL

LGTM.com is a great tool to detect possible errors. We report false positives:
  * **[github/codeql#5709](https://github.com/github/codeql/issues/5709)** C++ std::make_unique is considered as a stack variable.

### Other

* We used to build GNU Binutils with more pedantic Clang compiler as a part of continuous integration flow. During the procedure while resolving ~~[MIPT-MIPS/#147](https://github.com/MIPT-ILab/mipt-mips/issues/147)~~, a bug in GNU Binutils was found by [Kirill Nedostoev](https://github.com/inedostoev). Methodology was extracted to **[a separate repository](https://github.com/pavelkryukov/gnu-binutils-clang)** to find more bugs in Binutils and Clang.
*  ~~**[PR libstdc++/82685](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=82685)**~~ — missing 'noexcept' specifier for `string_view` literals

## External pull requests

* We improve RISC-V community infrastructure:
  * **[riscv/riscv-opcodes#23](https://github.com/riscv/riscv-opcodes/pull/23)**
  * **[riscv/riscv-opcodes#26](https://github.com/riscv/riscv-opcodes/pull/26)** by [Rustem Yunusov](https://github.com/BEANefiT)
  * **[riscv/riscv-tests#183](https://github.com/riscv/riscv-tests/pull/183)**
  * **[riscv/riscv-opcodes#41](https://github.com/riscv/riscv-opcodes/pull/41)**
  * **[riscv/riscv-opcodes#53](https://github.com/riscv/riscv-opcodes/pull/53)**
* Enhancements to Boost C++ libraries:
  * **[boostorg/multiprecision#130](https://github.com/boostorg/multiprecision/pull/130)**
* We contribute to POPL option parser library, listed in **[POPL 1.2.0 release note](https://github.com/badaix/popl/releases/tag/v1.2.0)**.
* Minor fixes for ELFIO: **[serge1/ELFIO#26](https://github.com/serge1/ELFIO/issues/26)**, **[serge1/ELFIO#27](https://github.com/serge1/ELFIO/issues/27)**, **[serge1/ELFIO#28](https://github.com/serge1/ELFIO/issues/28)**.
* Patches for GDB to support C++ simulators:
  * [`2283a21`](https://sourceware.org/git/gitweb.cgi?p=binutils-gdb.git;a=commit;h=2283a21049cdefb87cdd0f11df367266e3e029d1) _Change "xor" name in cpu_core to allow building with iso646.h or C++ compiler_ by [Vyacheslav Kompan](https://github.com/trexxet)
  * [`444b3fa`](https://sourceware.org/git/gitweb.cgi?p=binutils-gdb.git;a=commit;h=444b3faef5397eee5a06fe0e683d2ac3e6628fdc) _Add 'extern C' if simulator is written in C++_
  * [`8f0a214`](https://sourceware.org/git/gitweb.cgi?p=binutils-gdb.git;a=commit;h=8f0a21480babea5b22cba13a3bee722408ca57e3) _Include <string.h> to dis-asm.h to get strchr declaration_
  * [`dc7e818`](https://sourceware.org/git/gitweb.cgi?p=binutils-gdb.git;a=commit;h=dc7e818497f0af0a3ee569f6eee0ad74e19b4bc2) _sim: Fix definition of SIM_ARANGE_INLINE_
  * [`7516c26`](https://sourceware.org/git/gitweb.cgi?p=binutils-gdb.git;a=commit;h=7516c26f867b8c235f28a4d449efb9990125e0a1) _Do not expand macros to 'defined'_
  * [`f47674b`](https://sourceware.org/git/gitweb.cgi?p=binutils-gdb.git;a=commit;h=f47674be8e90a84edae49ec2b781201ea2f050bd) _sim-utils.c: prevent buffer overflow._
* Infrastructure improvements for CEN64:
  * https://github.com/n64dev/cen64/pull/100
  * https://github.com/n64dev/cen64/pull/101
  * https://github.com/n64dev/cen64/pull/102
  * https://github.com/n64dev/cen64/pull/104
  * https://github.com/n64dev/cen64/pull/105
  * https://github.com/n64dev/cen64/pull/107
  * https://github.com/n64dev/cen64/pull/108
  * https://github.com/n64dev/cen64/pull/109
  * https://github.com/n64dev/cen64/pull/110
  * https://github.com/n64dev/cen64/pull/137
  * https://github.com/n64dev/cen64/pull/141
  * https://github.com/n64dev/cen64/pull/142
  * https://github.com/n64dev/cen64/pull/143
  * https://github.com/n64dev/cen64/pull/144
* Fix for MS Visual Studio build of LibELF was reported to [Michael "Tired" Riepe](https://www.mr511.de/) who created the library. Unfortunately, Michael had not responded yet, so changes were published to **[WolfgangSt/libelf#1](https://github.com/WolfgangSt/libelf/pull/1)**.