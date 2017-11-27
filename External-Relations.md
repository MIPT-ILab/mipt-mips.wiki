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

In 2017, two seminars will be delivered to **[Lomonosov Moscow State University](https://www.msu.ru/en/)** students:
 * Day 1: Memory Hierarchy
 * Day 2: Out-of-Order Execution and Branch Prediction

## Collaboration projects

### MIPS

**[Robert Owen](https://www.imgtec.com/blog/author/robertowen/)**, Manager of [MIPS](https://www.mips.com/) University Programme visited MIPT-ILab in September 2017. _TBD_

## Bugs reported

MIPT-MIPS is an educational project, so we always want to teach most modern technologies and tools. However, they often contain bugs or some features are not implemented. That's why we report them in our nearest convenience.

* Fix for MS Visual Studio build of LibELF was reported to [Michael "Tired" Riepe](http://www.mr511.de/) who created the library. Unfortunately, Michael had not responded yet, so changes were published to **[WolfgangSt/libelf#1](https://github.com/WolfgangSt/libelf/pull/1)**.
* As a part of continuous integration flow, we build GNU Binutils with Clang, so some bugs are found:
  * ~~**[PR22245](https://sourceware.org/bugzilla/show_bug.cgi?id=22245)**~~ reported by [Kirill Nedostoev](https://github.com/inedostoev) while resolving ~~[#147](https://github.com/MIPT-ILab/mipt-mips/issues/147)~~, [fixed](https://github.com/bminor/binutils-gdb/commit/9ba5f27cdd15d22d6c5739ff5d2b1c81d796e114) by [Pavel Kryukov](https://github.com/pavelkryukov).
  * ~~**[PR22485](https://sourceware.org/bugzilla/show_bug.cgi?id=22485)**~~ reported and [fixed](https://github.com/bminor/binutils-gdb/commit/eb02c04dc3600e18bb06dc1ef8fc3cf9a967d550) by [Pavel Kryukov](https://github.com/pavelkryukov).
  * Methodology is maintained in [a separate repository](https://github.com/pavelkryukov/gnu-binutils-clang).
* Bugs in initialization of `std::string_view` as a constant expression were reported by [Pavel Kryukov](https://github.com/pavelkryukov) during implementation of Clang-Tidy checks:
  * **[PR libstdc++/82685](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=82685)** ([check-in](https://github.com/gcc-mirror/gcc/commit/01a6e9e7771310ed9b7d0195033cb33e78e094b1))
  * ~~**[PR#35054](https://bugs.llvm.org/show_bug.cgi?id=35054)**~~ in LLVM libc++ ([check-in](https://github.com/llvm-mirror/libcxx/commit/66db4e4fdd315ccff2c8bf21630f967a75f20aaf))
  * bumping **[PR#15481](https://bugs.llvm.org/show_bug.cgi?id=15481)** in Clang

## Related MIPT-ILab projects

* **[MDSP](https://github.com/MIPT-ILab/mdsp)** (2009 — 2012) project was a direct predecessor of MIPT-MIPS driven by [Alexander Titov](https://github.com/alexander-titov), Nikolay Kosarev, [Yuriy Baida](https://github.com/megabyde) and [Grigory Rechistov](https://github.com/grigory-rechistov).
* **[MIPT Scheme compiler](https://github.com/MIPT-ILab/mipt-scheme-compiler)** (2012 — 2014) is a [Scheme](https://en.wikipedia.org/wiki/Scheme_(programming_language)) compiler targeted to MIPS. The project was mentored by [Boris Shurygin](https://github.com/boris-shurygin) and [Robert Khasanov](https://github.com/robkh).
* [Alexander Titov's](https://github.com/alexander-titov) **[Digital Design course](https://github.com/alexander-titov/teaching/tree/master/courses/digital_design/MIPT)** (2015 — now) has many connections to our Computer Architecture course.

