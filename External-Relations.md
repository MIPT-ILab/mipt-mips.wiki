## Acknowledgments

Many sources of information have been used to develop the course. We are grateful to the authors of these courses:

 * 🇮🇱 **[Digital Computer Architecture (MAMAS)](http://webcourse.cs.technion.ac.il/234267)** at [Technion](http://www.technion.ac.il/en/).
 * 🇺🇸 **[CSE 378](https://courses.cs.washington.edu/courses/cse378/10sp/)** at [University of Washington](http://www.washington.edu/).
 * 🇺🇸 **[Computer Architecture Online Course by David Wentzlaff](https://www.coursera.org/course/comparch)** at [coursera.org](http://www.coursera.org) — one of the best online course on Computer Architecture.

## Referencing Projects and Courses

Our lectures and manuals have been cited by some communites. We appreciate your attention, feedback, and proposals!
* 🇸🇰 **[„Architektúra počítačových systémov“](http://www2.fiit.stuba.sk/~bernat/aps/)** course at [Slovak University of Technology in Bratislava](http://www.stuba.sk/english.html).
* 🇺🇦 **[Відкрита лабораторія електроніки „Lampa“](https://vk.com/kpi_lampa)** at [Igor Sikorsky Kyiv Polytechnic Institute](http://kpi.ua/en).

## Spin-offs

### Yandex

In 2014, [Alexander Titov](https://github.com/alexander-titov) prepared a „CPU Organization Course“ for [**Yandex**](https://yandex.com/company/) employees using MIPT-MIPS lectures material. Videos are available on YouTube:
 * Day 1: [Pipeline and Memory Hierarchy](https://youtu.be/uf3p0owPcfQ)
 * Day 2: [Out-of-Order Execution and Branch Prediction](https://youtu.be/7aA6CTwnz7c)
 * Day 3: [Real Example: Haswell Architecture](https://youtu.be/CGVC6km2zLI)

### MSU

In 2017, two seminars were delivered to **[Lomonosov Moscow State University](https://www.msu.ru/en/)** students at the department of Mathematical Cybernetics at the faculty of Computational Mathematics and Cybernetics:
 * Day 1: Memory Hierarchy
 * Day 2: Out-of-Order Execution and Branch Prediction

[Link to seminars schedule](http://mk.cs.msu.ru/index.php/%D0%A2%D0%B5%D0%BE%D1%80%D0%B8%D1%8F_%D1%83%D0%BF%D1%80%D0%B0%D0%B2%D0%BB%D1%8F%D1%8E%D1%89%D0%B8%D1%85_%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC_%D0%B8_%D0%BC%D0%B0%D1%82%D0%B5%D0%BC%D0%B0%D1%82%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%B8%D0%B5_%D0%BC%D0%BE%D0%B4%D0%B5%D0%BB%D0%B8_%D0%A1%D0%91%D0%98%D0%A1)

## Collaboration projects

### MIPS

**[Robert Owen](https://www.imgtec.com/blog/author/robertowen/)**, Manager of [MIPS](https://www.mips.com/) University Programme visited MIPT-ILab in September 2017. _TBD_

## Bugs reported

MIPT-MIPS is an educational project, so we always want to teach most modern technologies and tools. However, they often contain bugs or some features are not implemented. That's why we report them in our nearest convenience.

* Fix for MS Visual Studio build of LibELF was reported to [Michael "Tired" Riepe](http://www.mr511.de/) who created the library. Unfortunately, Michael had not responded yet, so changes were published to **[WolfgangSt/libelf#1](https://github.com/WolfgangSt/libelf/pull/1)**.
* As a part of continuous integration flow, we build GNU Binutils with more pedantic Clang compiler, so some bugs were found. Methodology and list of found bugs is maintained in [a separate repository](https://github.com/pavelkryukov/gnu-binutils-clang).
* Bugs in initialization of `std::string_view` as a constant expression were reported by [Pavel Kryukov](https://github.com/pavelkryukov) during implementation of Clang-Tidy checks:
  * ~~**[PR libstdc++/82685](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=82685)**~~ ­— missing 'noexcept' specifier for `string_view` literals
  * ~~**[PR libc++/35054](https://bugs.llvm.org/show_bug.cgi?id=35054)**~~ ­— missing 'noexcept' specifier for `string_view` literals ([check-in](https://github.com/llvm-mirror/libcxx/commit/66db4e4fdd315ccff2c8bf21630f967a75f20aaf))
  * **[PR clang-tidy/35457](https://bugs.llvm.org/show_bug.cgi?id=35457)** — „possible exception“ in constant expression
  * bumping ~~**[PR clang/15481](https://bugs.llvm.org/show_bug.cgi?id=15481)**~~ — constant expression should have implicit `noexcept` specification. Considered as WONTFIX since C++17 does not require that anymore.
* Type deduction bugs were found by [Pavel Kryukov](https://github.com/pavelkryukov) during implementation of COW strings:
  * ~~**[PR clang/35466](https://bugs.llvm.org/show_bug.cgi?id=35466)**~~ — Type deduction failure for explicit conversion operator with auto-deduced return type
  * **[PR clang-tidy/35468](https://bugs.llvm.org/show_bug.cgi?id=35468)** — Bogus warning about return type for templated assignment operator
* C++17 bugs in LLVM
  * **[PR clang-tidy/36283](https://bugs.llvm.org/show_bug.cgi?id=36283)** — False positive dead code detection for C++17 structured binding, found by [Pavel Kryukov](https://github.com/pavelkryukov) during refactoring activity.
  * **[PR clang/36284](https://bugs.llvm.org/show_bug.cgi?id=36284)** — False positive detection of unneeded declaration
 for user-defined literals used inside class templates. Bug observed by [Aleksandr Misevich](https://github.com/alex19999) while debugging [#276](https://github.com/MIPT-ILab/mipt-mips/pull/276)

## Related MIPT-ILab projects

* **[MDSP](https://github.com/MIPT-ILab/mdsp)** (2009 — 2012) project was a direct predecessor of MIPT-MIPS driven by [Alexander Titov](https://github.com/alexander-titov), Nikolay Kosarev, [Yuriy Baida](https://github.com/megabyde) and [Grigory Rechistov](https://github.com/grigory-rechistov).
* **[MIPT Scheme compiler](https://github.com/MIPT-ILab/mipt-scheme-compiler)** (2012 — 2014) is a [Scheme](https://en.wikipedia.org/wiki/Scheme_(programming_language)) compiler targeted to MIPS. The project was mentored by [Boris Shurygin](https://github.com/boris-shurygin) and [Robert Khasanov](https://github.com/robkh).
* [Alexander Titov's](https://github.com/alexander-titov) **[Digital Design course](https://github.com/alexander-titov/teaching/tree/master/courses/digital_design/MIPT)** (2015 — now) has many connections to our Computer Architecture course.

