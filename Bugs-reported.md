MIPT-MIPS is an educational project, so we always want to teach most modern technologies and tools. However, they often contain bugs or some features are not implemented. That's why we report them in our nearest convenience.

* Fix for MS Visual Studio build of LibELF was reported to [Michael "Tired" Riepe](http://www.mr511.de/) who created the library. Unfortunately, Michael had not responded yet, so changes were published to **[WolfgangSt/libelf#1](https://github.com/WolfgangSt/libelf/pull/1)**.
* As a part of continuous integration flow, we build GNU Binutils with more pedantic Clang compiler, so some bugs were found. Methodology and list of found bugs is maintained in **[a separate repository](https://github.com/pavelkryukov/gnu-binutils-clang)**.
* Bugs in initialization of `std::string_view` as a constant expression were reported by [Pavel Kryukov](https://github.com/pavelkryukov) during implementation of Clang-Tidy checks:
  * ~~**[PR libstdc++/82685](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=82685)**~~ ­— missing 'noexcept' specifier for `string_view` literals
  * ~~**[PR libc++/35054](https://bugs.llvm.org/show_bug.cgi?id=35054)**~~ ­— missing 'noexcept' specifier for `string_view` literals ([check-in](https://github.com/llvm-mirror/libcxx/commit/66db4e4fdd315ccff2c8bf21630f967a75f20aaf))
  * **[PR clang-tidy/35457](https://bugs.llvm.org/show_bug.cgi?id=35457)** — „possible exception“ in constant expression
  * bumping ~~**[PR clang/15481](https://bugs.llvm.org/show_bug.cgi?id=15481)**~~ — constant expression should have implicit `noexcept` specification. Considered as WONTFIX since C++17 does not require that anymore.
* Type deduction bugs were found by [Pavel Kryukov](https://github.com/pavelkryukov) during implementation of COW strings:
  * ~~**[PR clang/35466](https://bugs.llvm.org/show_bug.cgi?id=35466)**~~ — Type deduction failure for explicit conversion operator with auto-deduced return type
  * ~~**[PR clang-tidy/35468](https://bugs.llvm.org/show_bug.cgi?id=35468)**~~ — Bogus warning about return type for templated assignment operator
* C++17 bugs in LLVM
  * ~~**[PR clang/36283](https://bugs.llvm.org/show_bug.cgi?id=36283)**~~ — False positive dead code detection for C++17 structured binding, found by [Pavel Kryukov](https://github.com/pavelkryukov) during refactoring activity.
  * **[PR clang/36284](https://bugs.llvm.org/show_bug.cgi?id=36284)** — False positive detection of unneeded declaration
 for user-defined literals used inside class templates. Bug observed by [Aleksandr Misevich](https://github.com/alex19999) while debugging [#276](https://github.com/MIPT-ILab/mipt-mips/pull/276)
* Proposals for better detection of undefined behavior in bitwise operations:
  * **[Visual Studio 225040](https://developercommunity.visualstudio.com/content/problem/225040/c4293-false-positive-on-unreacheable-code.html)** — False positive on UB right shifting in unreachable code.
  * **[PR clang-tidy/36961](https://bugs.llvm.org/show_bug.cgi?id=36961)** — Clang-Tidy blames common C++ expression `1u << 2` as it contains a signed integer literal.
  * ~~**[PR clang-tidy/36963](https://bugs.llvm.org/show_bug.cgi?id=36963)**~~ — Clang-Tidy warns about signed operands of bitwise operators, but does not warn about signed operands of bitwise assignment operators (`&=, |=, ^=, <<=, >>=`)
* We contribute to POPL option parser library. Most of our contribution is listed in **[POPL 1.2.0 release note](https://github.com/badaix/popl/releases/tag/v1.2.0)**
* Minor fixes for ELFIO: **[serge1/ELFIO#26](https://github.com/serge1/ELFIO/issues/26)**, **[serge1/ELFIO#27](https://github.com/serge1/ELFIO/issues/27)**.