Tiny VM is a simple Virtual Machine builded in C++ using LLVM ad Boost library as dependecy. At the moment It works only with in Linux 64 bit. If you want to do a porting you've to compiled by yourself. 
I recommed to use clang++ to compile the project, it's the most complete CXX11 compiler open-source at the moment. The vm defines a new language based on concept programming paradigm ( such as XL). 
The bytecode and assembly are defined by llvm toolkit. The parser will be implemented with boost.spirit library. 

For more information of XL and concept programming see here:
http://xlr.sourceforge.net/Concept%20Programming%20Presentation.pdf 

Actually, i use the eclipse generated make files, you found the make file and binaries in Debug and Release folder. 
I'll release a configurable makefile as soon as possible.  