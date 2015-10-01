## MIPT-MIPS project Wiki

### [Lectures site](http://mipt-ilab.github.io/mipt-mips/)

### Assignments

* All assignments are available on [Assignments 2015 page](https://github.com/MIPT-ILab/mipt-mips-2015/wiki/Assignments-2015)

---

### Manuals

#### Environment and infrastructure

* [How to connect to our server](How-to-connect-to-ILab-servers) with preinstalled MIPS binutils.  
* [MIPS-binutils](MIPS binutils) installation guide: how to install MIPS binutils to your own Linux machine.

#### MIPS

* Instruction set: description instructions, including required in our project.  
* Registers: description of registers, their names and purposes.  
* Pseudo-instructions: description of common assembly macros used by MIPS compilers

#### Simulator development

* [Git & GitHub cheat sheet](https://github.com/MIPT-ILab/mipt-mips-2015/wiki/Git-&-GitHub-cheat-sheet): basic commands of Git, Git flow example and working with branches.
* C++ build and Make: short introduction into C++ project build organization and Make utility.
* [Code guidelines](https://github.com/MIPT-ILab/mipt-mips-2015/wiki/Code-guidelines): code style that we use in our project.
* Communication between modules through ports.

---
## Useful books and materials
### Microprocessor Arch/uArch

 * *[Computer Organization and Design: The Hardware/Software Interface, Patterson D.A., Hennessy J.L., 3rd Edition](http://lib.mipt.ru/book/267604/) (Eng)* — the main book for this course. It contains all that you need to know about the computer architecture and MIPS ISA.
 * *[Computer Architecture Online Course by David Wentzlaff](https://www.coursera.org/course/comparch) at [coursera.org](http://www.coursera.org) (Eng)* — one of the best online course on Computer Architecture.

### Programming

 * *[C++ manual, Herbert Schildt, 3rd edition](http://lib.mipt.ru/book/27518/)* (Rus) — this is the main book for studing C++ in this project. The complexity growths from the zero level, thus, even if you don't know C you can learn C++ using this book.
 * *[The C programming language, Kernighan B.W., Ritchie D.M.](http://lib.mipt.ru/book/266005)* (Rus) — although we are working mostly with C++, some elegant solutions can be made with "pure C", which means "K&R C".
 * *[Asim: A Performance Model Framework](http://www.ckluk.org/ck/papers/asim_ieeecomputer.pdf)* (Eng) is a paper about framework for CPU performance modeling, including features that we're reusing for MIPT-MIPS simulator.

### MIPS

 * *[MIPS Instruction Reference](http://www.mrc.uidaho.edu/mrc/people/jff/digital/MIPSir.html)* — the detailed list of MIPS instructions.
 * *[MIPS Instruction Converter](http://www.mipshelper.com/mips-converter.php)* — the good tool investigate MIPS instruction encoding.
 * *[MARS Syscalls Funstions](http://courses.missouristate.edu/kenvollmar/mars/help/syscallhelp.html)* — system calls that are implemented in MARS MIPS simulator and we re-use