## Introduction 

Source codes of programs are usually separated to several files. It improves readability of code, increases speed of rebuild, because you have to rebuild only few files; also it is more convinient for version control systems like SVN or Git.

The drawback is increased complexity of the build process. This wiki page will describe the most "popular" problems and common ways of solution.

---

## Types of C++ source and binary files

C++ source codes are divided in 2 big groups: _headers_ an _translated files_.
Translated files can be compiled to _objective files_, that can be linked together to _binary file_. Table below show common file extensions

| Type | File extensions |
|:-----|:----------------|
| Header | `.h`, `.hpp`    |
| Translated files | `.c`, `.cxx`, `.cpp`, `.cc` |
| Objective files  | **Windows:** `.obj`<br />**Linux:** `.o` |
| Executables | **Windows:** `.exe`<br />**Linux:** `.out`, no extension |
| Static libraries | **Windows:** `.lib`<br />**Linux:** `.a` |
| Dynamic libraries | **Windows:** `.dll`<br />**Linux:** `.so` |

---

### Headers

Headers **are not** compiled. They are needed just to declare classes, methods and functions that can be common for another headers and translated files. Header's content can be added to them with `#include` preprocessor directive.

#### `#include` directive

There are two options to include source files:

```cpp
   #include <filename>
   #include "filename"
```

First directive will find a file to include in directories that are specified by compiler options, so this method is commonly used for libraries headers, like STL or Boost, but your are able to provide more pathes to compiler using `-I` option:

```bash
   gcc file.c -I/home/my/includes/
```

Second directive will find a file in current directory. This method should be used to include headers from your projects. So, usually including code looks like:

```cpp
   #include <cstdio>
   #include <cstring> // C headers firstly

   #include <vector>
   #include <iostream> // C++ headers than

   #include <boost/filesystem.hpp>
   #include <libelf.h> // External libraries than

   #include "perfsim.h"
   #include "top/def.h" // Local after all
```

#### Include protectors

Imagine that your project have two header files, `a.h` and `b.h`. After expansion of preprocessor directives, you may face that `a.h` must include `b.h`, and `b.h` must include `a.h`. To avoid infinite recursion, special trick of _include protectors_ is widely used.

|Note: Usually this problem is not detected even by modern compilers and it is hard to understand by compiler logs.|
|:------------------------------------------------------------------------------------------------------------------------------------------------------:|

Source code in headers should look like:

```cpp
  /*
   * Copyright info, brief desciption etc.
   */

  #ifndef _UNIQUE_HEADER_NAME_
  #define _UNIQUE_HEADER_NAME_

  /* 
   * Code itself
   */

  #endif // _UNIQUE_HEADER_NAME_

```

|Warning: Macrovariable `_UNIQUE_HEADER_NAME_` must be unique for each `.h` file. It's strongly recommended to name it like file name, e.g. `simulator.h` should have `_SIMULATOR_H_` protector.|
|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|

This macro will gurantee that each header's content will be included only once.

---

### Translated files

Translated files are compiled **independently**. If you have correct header files, you are able to compile `main.cpp` file to `main.o`, wait 2 hours and than compile `function.cpp` to `function.o`.

GCC builds objective file by command:  
```bash
   g++ file.cc -c -o file.o
```

but usually more good arguments are passed, like this:  
```bash
   g++ file.cc -c -O2 -Wall -Werror -std=c++03 -o file.o
```

---

### Objective files and linking

Objective files contain binary code that can be run directly on target machine. One objective file correspondes to one translated file.

But, `.o` is not a complete program, some code that is called from objective file is contained in other objective file or in library, file contains only a **link** to this code. The process of combining of objective files is called **linkage** and performed by **linker**.

Common linker for GNU\Linux environment is `ld`, but command `gcc` can be used instead:

```bash
    gcc funcsim.o memory.o decoder.o -o funcsim.out
```

---

### Executable files

Executable files can be launched by OS, e.g. by user command. Therefore, one of source objectives should define entry point — `int main(int, char**)` method, otherwise linker won't be able to complete linkage.

---

### Static libraries

Static library is a merged objective file that can be linked during compilation of executables or other libraries. To produce it, following flow should be completed:

```bash
   gcc -c archsim.cpp -o archsim.o
   gcc -c decoder.cpp -o decoder.o
   gcc decoder.o archsim.o -o libarch.o
   ar rcs libarch.a libarch.o
```

After you may link this library to your program with `-l<libname>` flag:  
```bash
   gcc simulator.cpp –larch -o arch_simulator
```

|Note that all libraries that are used by GCC should have `libname.a` name!|
|:------------------------------------------------------------------------:|

You can provide to GCC a path where it should find static library with `-L` option:  
```bash
   gcc simulator.cpp –larch -o arch_simulator -L/usr/bin/libs
```

---

### Dynamic libraries ###

|Note: Dynamic libraries are not used in our project, we will skip them.|
|:---------------------------------------------------------------------:|

---

## Makefiles

### Why do we need makefiles?

As you've seen in previous paragraph, simple project can be build in a few commands:

```bash
gcc funcsim.cpp –c –O2 –Wall –std=c++03 –Werror
gcc memory.cpp  –c –O2 –Wall –std=c++03 –Werror
gcc decoder.cpp –c –O2 –Wall –std=c++03 –Werror
gcc perfsim.cpp –c –O2 –Wall –std=c++03 –Werror
gcc funcsim.o memory.o decoder.o –o funcsim.out -larch
gcc perfsim.o memory.o decoder.o –o perfsim.out –larch
```

Nobody will type this commands by hands everytime, so it's obvious to create a bash script or something like this. But, for really big projects, writing and debugging _of that script_ can be really complicated. That is the first reason to using special tool for building projects.

The second reason is about rebuilding. Imagine that you've touched only one small `.cpp` file, but if you're using script you have to rebuild everything. It can take even hours!

The solution has been suggested in 1970s and became a standard de-facto, it is called `make` utility.

---

### `make` basics

`make` is an utility that runs according to rules written in **Makefile**. Makefile is a plain text file (it's always named `Makefile` without any extension) distributed with project sources and documentation.

Makefile is a set of rules of build called **targets**. Each target contains three main parts:

```Makefile
   <output>: <dependency1> <dependency2> ...
   -TAB-<command>
```

  * `output` is a name of file that should be created as a result of `make output` command;
  * `dependencies` are files required for correct command completion separated by spaces. There can be no dependencies.
  * `command` is a shell command that performs creation of output file. Usually it is compiler or linker, but you are free to use any shell command, including own scripts. Common used case is `rm` for cleanup.

|Warning: `-TAB-` here is a symbol that is inserted by TAB key (`\t`). Spaces cannot be used here!|
|:-----------------------------------------------------------------------------------------------:|

For example, the rules for making simple program will look like:  
```Makefile
    func.o: func.cpp
        gcc func.cpp -c -o func.o

    main.o: main.cpp
        gcc main.cpp -c -o main.o

    program: func.o main.o
        gcc func.o main.o -o program
```

Each target is processed by following algorithm:  
```cpp
   function make(target) {
      foreach (dependency in target.get_dependecies()) {
          if (target_exists(dependency)) {
              make(dependency);
          }
          else if (!file_exists(dependency)) {
              error();
          }
      }
      if (!file_exists) {
          target.run_command();
      }
      else {
          foreach (dependency in target.get_dependecies()) {
              if (is_older(dependency, target)) {
                 target.run_command();
                 break;
              }
          }
      }
   }
```

For example, running of `make program` at first time is equal to following commands:
```bash
   gcc func.cpp -c -o func.o
   gcc main.cpp -c -o main.o
   gcc func.o main.o -o program
```

If you run `make program` second time, `make` will notice that everything is up-to-date and _won't do anything else_. Let's assume that we changed file `func.cpp` and run this command again. `Make` will understand that `main.o` is still up-tp-date and won't rebuild it:  
```bash
   gcc func.cpp -c -o func.o
   gcc func.o main.o -o program
```

|Note: All information above is enough for writing good makefiles in our project, but if you want to be experienced in Makefile, you may use tricks described below. |
|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|

---

### Automatic variables

To make your makefile more flexible, you may use _automatic macrovariables_. Here is list of the most popular ones:

  * `$@`  —  target name.
  * `$<`  —  first dependency name.
  * `$?`  —  all dependencies more relevant than target (only changed dependencies)
  * `$+`  —  all dependencies
  * `$^`  —  all dependencies without repeats

Our example will look like:  
```Makefile
    func.o: func.cpp
        gcc $+ -c -o $@
```

---

### User variables

You may create own macrovariables and use them:  
```Makefile
   SRC_DIR = source
   C_FILES = $(SRC_DIR)/func.cpp $(SRC_DIR)/main.cpp
```

Variables can be set from console:  
```bash
   `make all DEBUG=1`
```

or set by directives:  
```Makefile
ifeq ($(DEBUG), 1) 
	C_FLAGS = -O0 –g –DENABLE_TRACE=1
else
	C_FLAGS = -O3
endif
```

Some variables are set by default in Linux environment and can be changed locally:

  * `CC` — C compiler
  * `CFLAGS` — C compiler flags
  * `LDFLAGS` — Linker flags
  * `CXX` — C++ compiler
  * `CXXFLAGS` — C++ compiler flags

To make your project more platform-independent, you may use shell-generated variables:

  * `$(shell uname -m)` returns architecture of current PC  (i686 or x86\_64 )
  * `$(shell uname -o)` returns OS name  (GNU/Linux, Cygwin  …)

---

### Substitutions, implicit targets

Finally, to avoid re-typing of filenames, you are free to use trick of _implicit targets_. Rule below describes making of any `*.o` file from `OBJ_DIR`:

```Makefile
$(OBJ_DIR)/%.o: $(SRC_DIR)/%.c
	$(CC) $(CFLAGS) $< -c -o $@
```

This trick becomes even more powerful with substitution pattern. For example, if you want to get list of objective files from source files, you may write this code:

```Makefile
OBJS_FILES = ${C_FILES: $(SRC_DIR)/%.c=$(OBJ_DIR)/%.o} 
```

---

## Example of makefile

Let's unite all described tricks. The Makefile looks like:

```Makefile
CC := gcc
CFLAGS := -Wall

ifeq ($(DEBUG), 1)
	CFLAGS := $(CFLAGS) -O0 -g
else
	CFLAGS := $(CFLAGS) -O2
endif

SRC_DIR := source
BIN_DIR := bin
OBJ_DIR := obj

C_FILES := $(SRC_DIR)/func.c $(SRC_DIR)/main.c
OBJS_FILES := ${C_FILES:$(SRC_DIR)/%.c=$(OBJ_DIR)/%.o}

$(OBJ_DIR)/%.o: $(SRC_DIR)/%.c
	$(CC) $(CFLAGS) $< -c -o $@

$(BIN_DIR)/program: $(OBJS_FILES)
	$(CC) $(LDFLAGS) $^ -o $@

all: build_dirs $(BIN_DIR)/program

build_dirs:
	mkdir –p $(BIN_DIR)
	mkdir –p $(OBJ_DIR)

clean:
	rm -rf $(BIN_DIR)
	rm -rf $(OBJ_DIR)
```

It looks scary, doesn't it? :-)