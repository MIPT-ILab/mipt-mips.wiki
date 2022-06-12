MIPT-V is an educational project, so we always want to teach most modern technologies and tools. However, they often contain bugs or some features are not implemented. That's why we report them in our nearest convenience.

## Compiler and tools bugs reported

### LLVM

All bugs are found and reported by Pavel Kryukov, unless mentioned otherwise.

* Clang++ bugs:
  * **[llvm-project/llvm#35632](https://github.com/llvm/llvm-project/issues/35632)** — False positive detection of unneeded declaration
 for user-defined literals used inside class templates. Bug observed by [Aleksandr Misevich](https://github.com/alex19999) while debugging ~~[MIPT-MIPS/#276](https://github.com/MIPT-ILab/mipt-mips/pull/276)~~

* libc++ bugs:
  * ~~**[llvm-project/llvm#34402](https://github.com/llvm/llvm-project/issues/34402)**~~ ­— missing 'noexcept' specifier for `string_view` literals ([check-in](https://github.com/llvm-mirror/libcxx/commit/66db4e4fdd315ccff2c8bf21630f967a75f20aaf))

* Static Analyzer false positives and UX enhancements:
  * ~~**[llvm-project/llvm#35631](https://github.com/llvm/llvm-project/issues/35631)**~~ — False positive dead code detection for C++17 structured binding
  * _**[llvm-project/llvm#43410](https://github.com/llvm/llvm-project/issues/43410)**_ — cplusplus.NewDeleteLeaks should not report on system headers
  * **[llvm-project/llvm#44859](https://github.com/llvm/llvm-project/issues/44859)** —  NewDeleteLeaks reports false positive with shared_ptr

* Clang-Tidy false positives and UX enhancements:
  * ~~**[llvm-project/llvm#34805](https://github.com/llvm/llvm-project/issues/34805)**~~ — „possible exception“ in constant expression
  * ~~**[llvm-project/llvm#39117](https://github.com/llvm/llvm-project/issues/39117)**~~ — fuchsia-multiple-inheritance should not warn on class forward declaration.
  * ~~**[llvm-project/llvm#39945](https://github.com/llvm/llvm-project/issues/39945)**~~ — do not try to reinvent a constexpr version of `#define COMMA ,`.
  * ~~**[llvm-project/llvm#39946](https://github.com/llvm/llvm-project/issues/39946)**~~ — do not try to reinvent a constexpr version of `#define STRING(x) # x`.
  * ~~**[llvm-project/llvm#39947](https://github.com/llvm/llvm-project/issues/39947)**~~ — support regexp for NOLINT statements.
  * ~~**[llvm-project/llvm#33950](https://github.com/llvm/llvm-project/issues/39950)**~~ — `int main()` cannot have `std::array` as an argument.
  * ~~**[llvm-project/llvm#39979](https://github.com/llvm/llvm-project/issues/39979)**~~ — `std::string` is not a magic number.
  * ~~**[llvm-project/llvm#39986](https://github.com/llvm/llvm-project/issues/39986)**~~ — template instantiations should not expose enums as 'magic numbers'.
  * **[llvm-project/llvm#42454](https://github.com/llvm/llvm-project/issues/42454)** — do not warn about ODR violation for constexpr template variable.
  * **[llvm-project/llvm#43376](https://github.com/llvm/llvm-project/issues/43376)** — fuchsia-multiple-inheritance should not warn on template class instantiation.
  * ~~**[llvm-project/llvm#43574](https://github.com/llvm/llvm-project/issues/43574)**~~ — bugprone-branch-clone false positive with template functions and constexpr
  * ~~**[llvm-project/llvm#44161](https://github.com/llvm/llvm-project/issues/44161)**~~ — bugprone-infinite-loop false positive with CATCH2
  * **[llvm-project/llvm#44852](https://github.com/llvm/llvm-project/issues/44852)** — readability-simplify-boolean-expr should not trigger on if statement with initializer
  * ~~**[llvm-project/llvm#45580](https://github.com/llvm/llvm-project/issues/45580)**~~ — hicpp-use-nullptr does not make sense with spaceship operator
  * **[llvm-project/llvm#53961](https://github.com/llvm/llvm-project/issues/53961)** — hicpp-use-nullptr does not make sense with spaceship operator (reopened)
  * **[llvm-project/llvm#53997](https://github.com/llvm/llvm-project/issues/53997)** — cppcoreguidelines-pro-bounds-constant-array-index can be smarter for std::array
  * ~~**[llvm-project/llvm#54011](https://github.com/llvm/llvm-project/issues/54011)**~~ — misc-redundant-expression false positive with operator== overload
* Clang-Tidy `hicpp-signed-bitwise` has a special attention as we do lots of shifts
  * ~~**[llvm-project/llvm#36311](https://github.com/llvm/llvm-project/issues/36311)**~~ — bitwise assignment operators (`&=, |=, ^=, <<=, >>=`) should be analyzed
  * ~~**[llvm-project/llvm#36309](https://github.com/llvm/llvm-project/issues/36309)**~~ — do not blame `1u << 2` for containing a signed integer literal.
  * **[llvm-project/llvm#44322](https://github.com/llvm/llvm-project/issues/44322)** — hicpp-signed-bitwise.IgnorePositiveIntegerLiterals should be recursive
  * **[llvm-project/llvm#44391](https://github.com/llvm/llvm-project/issues/44391)** — hicpp-signed-bitwise false positive with byte swapping code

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
  * **[riscv/riscv-opcodes#112](https://github.com/riscv/riscv-opcodes/pull/112)**
  * **[riscv/riscv-opcodes#113](https://github.com/riscv/riscv-opcodes/pull/113)**
  * **[riscv/riscv-opcodes#114](https://github.com/riscv/riscv-opcodes/pull/114)**
  * **[riscv/riscv-opcodes#118](https://github.com/riscv/riscv-opcodes/pull/118)**
  * **[riscv/riscv-opcodes#119](https://github.com/riscv/riscv-opcodes/pull/119)**
  * **[riscv/riscv-opcodes#120](https://github.com/riscv/riscv-opcodes/pull/120)**
  * **[riscv/riscv-opcodes#121](https://github.com/riscv/riscv-opcodes/pull/121)**
  * **[riscv/riscv-opcodes#122](https://github.com/riscv/riscv-opcodes/pull/122)**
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