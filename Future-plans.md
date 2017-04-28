The nearest objective is to create performance model of classical 5-stage MIPS CPU using most of the features described by Hennessy and Patterson:

* Branch prediction
* Data and Instruction caches
* Data bypassing and non-unified pipelines

 Then, possible main directions are:

* Forking project to create model of out-of-order superscalar MIPS, like R10000.
* Verilog model of 5-stage MIPS CPU aligned with performance model.
* Multicore/Multithread modeling support with cache coherence models.
* Encapsulation of ISA and switch to multi-ISA simulation: MIPS, RISC-V, and ARM.