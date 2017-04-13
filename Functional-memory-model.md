### ELF Parser

The `class ElfSection` implements functionality to parse a MIPS executable file, download and store content of all their sections. The class is defined in `func_sim/elf_parser/elf_parser.h`.

#### Download contents of an ELF section

Functionality for parsing ELF executable files of the MIPS architecture is already implemented. To create a vector of objects of `ElfSection` class that contain the data of all the section in the binary, you have to invoke the following static function:

```cpp
static void getAllElfSections( const char* elf_file_name,
                               vector<ElfSection>& sections_array /*used as output*/);
```

with the following parameters:

* **`elf_file_name`** - name of a MIPS executable file (e.g. `mips_bin_exmpl.out`). You can find examples of such files in `trunk/tests/samples/` or even create your own files (for more information see `README.txt` in that folder).
* **`sections_array`** - [STL vector](http://www.cplusplus.com/reference/vector/vector/) that is used as output container (don't worry you will be able to complete this task even if you don't know STL).

You can see how it works in `trunk/func_sim/elf_parser/main.cpp`. This file implements `elf_parser` program that downloads and prints all the sections from the executable file given as the only parameter (e.g. `./elf_parser mips_bin_exmpl.out`). The output will be something like the following:
```bash
Dump ELF section ".reginfo"
  size = 24 Bytes
  start_addr = 0x400094
  Content:
    0x400094:    000c0000
  ....
    0x4000a8:    70814100

Dump ELF section ".text"
  size = 16 Bytes
  start_addr = 0x4000b0
  Content:
    0x4000b0:    41000b3c
    0x4000b4:    cc006b25
    0x4000b8:    04006a8d
  ....

Dump ELF section ".data"
  size = 192 Bytes
  start_addr = 0x4100c0
  Content:
    0x4100c0:    00010203
    0x4100c4:    04050607
    0x4100c8:    08090000
    0x4100cc:    07000000
    0x4100d0:    0b000000
    0x4100d4:    0d000000
  ....
```

To build `elf_parser` just type `make` in `trunk/func_sim/elf_parser/`.

Compare the output of this program with the data printed by the standard `mips-objdump` (`mips-objdump -D mips_bin_exmpl.out`). You can see that each byte has the same value, but bytes in a words are mirrored. It occurs, because `mips-objdump` prints each word as a value of 4 Bytes from left to right (the least significant byte on the left), but `elf_parser` prints each word per byte from right to the left.

---

### Functional Memory

The functional memory is an abstraction that present how the memory is defined in the **ISA**. In the other word, it is how a programmer sees the memory. Note that functional memory does not reflect the organization of the memory in the real machine.

In short, the functional memory is a sequence of bytes. Each of them has unique address and can be read and written using it.

The `FuncMemory` class implements a functional memory model. It provides interfaces to parse an ELF formatted executable file, download and store content of ELF sections, read and write data. The class is defined in `trunk/func_sim/func_memory/func_memory.h`.

#### Hierarchy of Functional Memory

The typical address size for the MIPS architecture is equal to 32 bits, i.e. the memory size is 2^32 = 4 GB. It is clear that such amount of memory cannot be assigned in the simulator. Moreover, an usual program uses significantly less memory.

In order to not allocate the whole required bytes at once, but still be able to read or write by any address, the functional memory is organized as a hierarchy.

|Note: that is done only because of the limitation of our program model and does not reflect the real memory organization.|
|------------------------------------------------------------------------------------------------------------|

There are three levels in our implementation of the functional memory:  
* The lowest level is a **page**. It is a block of bytes that keeps the real data.
* The middle level is a **set of pages**. It is an array of pointers to all pages that includes in the set.
* The highest level is an **array of sets**.

The hierarchy is shown on the following picture:  
![Functional memory heirarchy](https://github.com/MIPT-ILab/ca-lectures/blob/master/pictures/assigment%201/functional_memory_heirarchy.png)

`NULL` means that this `set` or `page` has not been written yet and the memory for it is not allocated in the simulator.

The values of `set number`, `page number` and `offset` can be extracted directly from the memory address. The following picture shows the address separating:  
![Address separating](https://github.com/MIPT-ILab/ca-lectures/blob/master/pictures/assigment%201/address_separating.png)

#### Simplified Hierarchy of Functional Memory

If the three level hierarchy is too complex for you, it is possible to implement a simpler hierarchy described in this section. Note that in this case you will receive lower mark, but it is better than nothing.

In the simplified version the functional memory is just an static array of bytes (i.e. no dynamic memory allocation). In this case the size of your memory will be small and can be able to process only a limited range of memory address. For our work, it will be enough to process only addresses from the following range: `[0x3FFFF0; 41FFF0]`. Therefore, the array will contain 0x20000 bytes. As it is not a very larger number, it can be allocated at once statically.

| Note: if you decide to choose this option you should not care about address separation into `set`, `page` and `offset`. |
|------------------------------------------|

---

### Download contents of ELF sections

An object of `FuncMemory` class is initialized taking the information from the binary ELF file. To create an object of `FuncMemory` class and download context of ELF sections, you have to invoke its constructor:

```cpp
FuncMemory ( const char* executable_file_name,
             uint64 addr_size = 32,
             uint64 page_num_size = 10,
             uint64 offset_size = 12);
```

with the following parameters:
* **`elf_file_name`** - name of a MIPS executable file (e.g. `mips_bin_exmpl.out`). You can find examples of such files in `trunk/tests/samples/` or even create your own files (for more information see `README.txt` in that folder).
* **`addr_size`** - the size of the memory address (number of bits).
* **`page_num_size`** - the number of bits in the memory address that represent the page number inside the set.
* **`offset_size`** - the number of bits in the memory address that represent the byte number inside the page.

You can see how it should work in `trunk/func_sim/func_memory/main.cpp`. This file implements `func_memory` program that downloads sections from an executable file given as the only parameter (e.g. `./elf_parser mips_bin_exmpl.out`) and prints the contents of the functional memory. To build `func_memory` just type `make` in `trunk/func_sim/func_memory/`.

---

### Read and write data

##### `read` method

Class `FuncMemory` contains only one method to read the data of the stored section:  
```cpp
uint64 read( uint64 addr, unsigned short num_of_bytes = 4) const;
```

It returns a value stored in the byte sequence, which length is equal to `num_of_bytes` and the address of the first byte of which is equal to `addr`.

For example, if the functional memory has the following content (the order of bits into the bytes are **from left to right**):
```bash
0x400090    0x400091    0x400092     <-- addresses of bytes
    |           |           |
... | 0001 0011 | 0011 1000 | 1111 0010 | 1101 0000 | ...
```

Then `read( 0x400091, 2)` return the value of subsequence `| 0011 1000 | 1111 0010 |`, which is equal to `0x4f1c`.


##### `startPC` method

This method just return the start address of `.text` and has the following declaration:  
```cpp
uint64 startPC() const;
```

It is used to know where the first instruction of the program is located.


##### `write` method

It is similar to the `read` despite the fact that the data is not read, but written by the specified address. The method has the following interface:  
```cpp
void write( uint64 value, uint64 addr, unsigned short num_of_bytes = 4);
```

##### `dump` method

This method is used to display the contents of the functional memory. It should print the information in the format like `dump` method of the `ElfParser` class does.

---