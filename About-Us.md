This project is a part of [ILab](https://mipt-ilab.github.io/) activity at [Moscow Institute of Physics and Technology](http://mipt.ru/english) (MIPT) led by [Intel](http://www.intel.com) employees.

The aim of the project is to teach the students the computer architecture through development of a microprocessor implementing the [MIPS](http://en.wikipedia.org/wiki/MIPS32) instruction set in both functional and performance simulators.

### Acknowledgments

Many sources of information have been used to develop the course. We are grateful to the authors of these courses:

 * *[Digital Computer Architecture (MAMAS)](http://webcourse.cs.technion.ac.il/234267)* at [Technion](http://www.technion.ac.il/en/).
 * *[CSE 378](https://courses.cs.washington.edu/courses/cse378/10sp/)* at [University of Washington](http://www.washington.edu/)
 * *[Computer Architecture Online Course by David Wentzlaff](https://www.coursera.org/course/comparch) at [coursera.org](http://www.coursera.org)* — one of the best online course on Computer Architecture.

### Related projects

**[MDSP](https://github.com/MIPT-ILab/mdsp)** (2009 — 2012) project was a direct predecessor of MIPT-MIPS driven by [Alexander Titov](https://github.com/alexander-titov), Nikolay Kosarev, [Yuriy Baida](https://github.com/megabyde) and [Grigory Rechistov](https://github.com/grigory-rechistov).

**[MIPT Scheme compiler](https://github.com/MIPT-ILab/mipt-scheme-compiler)** (2012 — 2014) is a [Scheme](https://en.wikipedia.org/wiki/Scheme_(programming_language)) compiler targeted to MIPS. The project was mentored by [Boris Shurygin](https://github.com/boris-shurygin) and [Robert Khasanov](https://github.com/robkh).

**[Digital Design course](https://github.com/alexander-titov/teaching/tree/master/courses/digital_design/MIPT)** (2015 — now) by Alexander Titov which has many connections to our Computer Architecture course.

### Brief project history

 * **2012:** Alexander and [Pavel](https://github.com/pavelkryukov) replaced MDSP project with new project "uArchSim". More common MIPS became target ISA instead of complicated MDSP, focus was moved from simulation to computer architecture theory.
 * **2013:** Project got new pun name "MIPT-MIPS". Mentors attempted to use FPGA for modeling, but the idea was postponed due to external circumstances.
 * **2014:** Alexander and Pavel continued MIPT-MIPS project, adding new lectures material and assignments.
 * **2015:** Project moves from GoogleCode SVN to GitHub. Since Alexander started his [Digital Design course](https://github.com/alexander-titov/teaching/tree/master/courses/digital_design/MIPT), the new mentors team consists of Pavel Kryukov and Igor Smirnov.
 * **2016:** Project takes a half-year hiatus and starts on February 2017 with brand new assignments.
 * **2017:** _TBD_

### Simulator changelist

_For the full simulator changelist, please check [our releases page](https://github.com/MIPT-ILab/mipt-mips/releases)_
* **2013:** Elf parser, functional model
* **2015:** MIPS disassembler, functional model
* **2016:** Performance model, standalone cache simulator
* **2017:** Branch prediction

### Current mentors

| [Pavel Kryukov](https://github.com/pavelkryukov) | [Igor Smirnov](https://github.com/igorsmir-ilab) |
| :----: | :----: |
| _lectures_ | _code review assistance_ |
| ![](https://avatars3.githubusercontent.com/u/11466405?s=150) | ![](https://avatars3.githubusercontent.com/u/13997956?s=150) |

### Legal information

MIPT-MIPS source code is distributed under the terms of MIT License.

The lectures have been created by Alexandr Titov, Pavel Kryukov and Igor Smirnov. The content is distributed under the terms of the [CC BY-SA 3.0 License](https://creativecommons.org/licenses/by-sa/3.0/).

Intel and the Intel Logo are registered trademarks in the U.S. and/or other countries.
MIPS is a registered trademark of Imagination Technologies.
Other names and brands may be claimed as the property of others.

### Thanks

We're very pleased to thank everybody who worked together with us on this and related projects as a mentor:

  * Nikolay Kosarev (2009 — 2010)
  * [Yuriy Baida](https://github.com/megabyde) (2010 — 2011)
  * [Grigory Rechistov](https://github.com/grigory-rechistov) (2010 — 2011)
  * [Alexandr Titov](https://github.com/alexander-titov) (2009 — 2015)

Our special thanks are dedicated to MIPT-ILab laboratory leaders who makes our work with student possible and efficient:

  * Ivan Sidorenko (2009 — 2010)
  * Evgeny Paramonov (2010 — 2014)
  * Oksana Gareeva (since 2014)

and to Dr. Arnold Plotkin who organized collaboration between Intel and MIPT.

And, finally, we thank all the students participated in MIPT-MIPS through these years:

| 2012/2013 | 2013/2014 | 2014/2015 | 2015/2016 | 2016/2017 | 2017/2018 |
| :----: | :----: | :----: | :----: | :----: | :----: |
| Borody Dmitry | Alehin Andrey | Abramov Semyon | Chirkov Grigoriy | Karasev Ivan ||
| Kochetygov Andrey | Vladislav Fofanov | Belikov Ilya | Gaynullin Dmitriy | Korepanov Georgiy ||
| Kravtcov Alexander | Grevcev Nikita | Dmitry Ermilov | Khakhulin Taras | Piskunov Aleksey ||
| Limonova Elena | Gusarov Aleksei | Goncharov Ilya | Kiseleva Diana | Selnitsky Ilya ||
| Mullayanov Timur | Isupov Sergey | Korolev Kirill | Koposov Denis | Seppar Aleksandr ||
| Neufeld Erwin | Kayda Aleksandr | Kunakhov Ivan | Krotov Ilya | Sidorenko Anton ||
| Patushin Alexander | Khatskevich Alex | Ladin Oleg | Kuzmin Igor | Smirnov Vladislav ||
| Perepechkin Ilya | Konychev Valery| Lyubogoschev Mikhail | Levitskiy Ilya | ||
| Poroshin Pavel | Kurapov Petr | Matveev Igor | Melnikov Grigoriy | ||
| Rozhnyov Alexander |  Lysenko Pavel | Nasonov Andrey | Nagapetyan Albert | ||
| Samarin Yuri | Mitrokhin Anton | Panov Vladimir | Paramonov Aleksandr | ||
|  | Rybakov Stephan | Prokopenko Denis | Prutyanov Viktor | ||
|  | Solomatin Ilya | Pronin Alexander | Shashev Aleksandr | ||
|  |  | Romanenkov Andrey | Tvelov Rafael | ||
|  |  | Saenko Anna | Yarmuhametov Vadim | ||
|  |  | Saydumarov Valery | Zavodskikh Roman | ||
|  |  | Shakirov Anvar | | ||
|  |  | Sidorov Alexey | | ||
|  |  | Tvere Mikhail | | ||


### Contact info

Pavel Kryukov: pavel.kryukov@phystech.edu  
Igor Smirnov: igor.smirnov@phystech.edu