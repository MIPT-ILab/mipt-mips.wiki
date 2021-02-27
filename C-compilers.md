MIPT-MIPS uses C++20 features, so you have to use one of these compilers or their newer versions:
* GCC 10
* Clang 10.0.0
* Apple LLVM 12.0.0
* MS Visual Studio 2019 16.8

Usually people use GCC and Ubuntu/Debian, and there is an instruction [how to update GCC to GCC 7](https://gist.github.com/jlblancoc/99521194aba975286c80f93e47966dc5).

If you want to build with specific version of compiler, run use following syntax to call CMake:

```bash
CC=clang-10 CXX=clang++-10 cmake /path/to/mipt/mips/simulator/CMakeLists.txt
```