# Creating Makefile for C/C++ Code 

Makefile is a file that automates the compilation, building, and maintenance of the program. 
It is used to decide which parts of a large program need to be compiled/recompiled. 
It works by defining dependencies, rules between different files and automating the compilation and linking steps. 
Make consists of a series of rules, a target, and command to build the target. 
Rules define the relationship between files and action required to build or update them. 

## Steps to create a Makefile

* You need to install c/c++ compiler: https://gcc.gnu.org/install/
* Create a new file called "Makefile": The file should be in the same directory as your .c or .cpp files. 
* Makefile format: In the Makefile indentation should be “Tab”.
  ```
  targets: prerequisites
  	command
  	command
  	Command
  ```
* **How does it work:** It starts with the first target listed in the Makefile, often named "all" or "default." It then recursively checks the dependencies of that target and builds them if they are out-of-date or do not exist. Makefile uses a directed acyclic graph (DAG) to determine the dependencies and execute the rules accordingly.

* **[Compiling a C/C++ program](https://www.geeksforgeeks.org/compiling-a-c-program-behind-the-scenes/):**
  * Preprocessing: The first stage where all the preprocessing commands will be executed.
  * Compilation: In this stage, the preprocessed code will be compiled to object files. Every source code file (.c or .cpp file) will be compiled to a object file (.o) . 
  * Linking: Subsequently, these object files are linked together to produce the final executable binary file.
  * Execution: The resulting executable file is a binary file that can be run on your system. 

* Implicit Rules

  ```
  CC: Program for compiling C programs; default cc
  CXX: Program for compiling C++ programs; default g++
  CFLAGS: Extra flags to give to the C compiler
  CXXFLAGS: Extra flags to give to the C++ compiler
  CPPFLAGS: Extra flags to give to the C preprocessor
  LDFLAGS: Extra flags to give to compilers when they are supposed to invoke the linker (starts with “ -L”
  LIBS: Libraries to link against
  ```

* Common Flags for C/C++:
  * Optimization flags: -O2 enables level 2 optimization, while -O3 enables level 3 optimization. Each level of optimization automatically enables some flags for optimization. 
https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html 
  * Debugging flags: To include debugging information in the compiled executable, use the -g flag. 
  * Warning flags: -Wall enables commonly used warning options, while -Werror treats warnings as errors, making the compilation fail if any warnings are generated.
  * Include directories or headers: If your code relies on header files located in non-standard directories, you can use the -I flag followed by the directory path to add it to the include search path. For example, -I/path/to/headers.
  * Preprocessor definitions: -D flag followed by the macro definition. For example, -DDEBUG defines the DEBUG macro, which can be used in your code for conditional compilation.
  * C/C++ Standard: When compiling C code, the -std flag can be used to specify the version of the C/C++ standard to adhere to. 

* If/else condition: 
  ```
  ifeq ($(var), ok)
  	echo "var equals ok"
  else
  	echo "nope"
  endif
  ```

* Wildcard (%) Operator: It's used to create rules for all files of a specific type. 
  ```
  %.o: %.c
  	$(CC) -c -o $@ $< $(CFLAGS)
  ```

* Example: 

  ```
  CC=g++
  #compiler flag
  CFLAGS= -g -O3 -Wall -std=c++11

  OBJECTS= common.o functions.o main.o
  BINARY= Program

  all: $(BINARY)

  $(BINARY): $(OBJECTS)
  	$(CC) -o $(BINARY) $(OBJECTS) $(CFLAGS)

  %.o: %.cpp
  	$(CC) -c $(CFLAGS) $<

  clean: 
  	rm *.o $(BINARY)
  ```