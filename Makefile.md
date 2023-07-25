# Creating Makefile for C/C++ or Fortran Code 

## Compiling a [C/C++](https://gcc.gnu.org/) or [Fortran](https://gcc.gnu.org/wiki/GFortran) program
You need to install the compiler
  * C/C++ compiler: https://gcc.gnu.org/install/
  * Fortran compiler: https://gcc.gnu.org/wiki/GFortran/
#### Compiling Steps
* Preprocessing: The first stage where all the preprocessing commands will be executed. The preprocessor executes the directives that start with a '#' (#include, #define, and others).
* Compilation: In this stage, the preprocessed code will be compiled to object files. Every source code file (.c or .cpp file) will be compiled to a object file (.o). The -c option tells the compiler to generate the object file (.o).
  
  ``` 
  gcc -c main.c 
  g++ -c main.cpp
  gfortran -c main.f90
  ```
* Linking: Subsequently, these object files are linked together to produce the final executable binary file. Using -o option we define the name of final executable file. 
  ``` 
  gcc -o program main.o functions.o
  g++ -o program main.o functions.o
  gfortran -o program main.o functions.o
  ```
* Execution: The resulting executable file is a binary file that can be run on your system. 
  ```
  ./program
  ```
#### Compiler Flags
You can view the compiler flags using --help option. 
```
gcc --help
g++ --help
gfortran --help
```
##### List of commonly used flags
* Optimization flags: -O2 enables level 2 optimization, while -O3 enables level 3 optimization. Each level of optimization automatically enables some flags for optimization. 
https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html 
* Debugging flags: To include debugging information in the compiled executable, use the -g flag. 
* Warning flags: -Wall enables commonly used warning options, while -Werror treats warnings as errors, making the compilation fail if any warnings are generated.
* Include directories or headers: If your code relies on header files located in non-standard directories, you can use the -I flag followed by the directory path to add it to the include search path. For example, -I/path/to/headers.
* Preprocessor definitions: -D flag followed by the macro definition. For example, -DDEBUG defines the DEBUG macro, which can be used in your code for conditional compilation.
* C/C++ Standard: When compiling C code, the -std flag can be used to specify the version of the C/C++ standard to adhere to.  
  ```
  gcc -O3 -Wall -g -I/path/to/include -L/path/to/lib -o program main.c
  g++ -O3 -Wall -g -std=c++11 -I/path/to/include -L/path/to/lib -o program main.cpp
  gfortran -O3 -Wall -g -I/path/to/include -L/path/to/lib -o program main.f90
  ```

#### Environment Variables
Different environment paths are used for different purposes:
* PATH: This environment variable is used to find the executable programs. It includes a list of directories, separated by a colon (:). Environment variable for binary files.
* LD_LIBRARY_PATH: This variable is used by the dynamic linker (ld) to find required shared libraries. By default linux only looks into /usr/lib for the libraries, so we can add more locations by exporting the LD_LIBRARY_PATH variable.
  ```
  export LD_LIBRARY_PATH=/path/to/lib:$LD_LIBRARY_PATH
  ```
## Makefile

Makefile is a file that automates the compilation, building, and maintenance of the program. 
It is used to decide which parts of a large program need to be compiled/recompiled. 
It works by defining dependencies, rules between different files and automating the compilation and linking steps. 
Make consists of a series of rules, a target, and command to build the target. 
Rules define the relationship between files and action required to build or update them. 

* Create a new file called "Makefile": The file should be in the same directory as your source code files (.c, .cpp, or .f90 files). 
* Define the compiler and compiler flags.
* Define the environment variables.
* **Makefile format:** In the Makefile indentation should be “Tab”.
  ```
  defining compiler
  defining compiler flags and environment variables 

  targets: prerequisites
  	command
  	command
  	Command
  ```
* **How does it work:** It starts with the first target listed in the Makefile, often named "all" or "default." It then recursively checks the dependencies of that target and builds them if they are out-of-date or do not exist. Makefile uses a directed acyclic graph (DAG) to determine the dependencies and execute the rules accordingly.

### Implicit Rules

  ```
  CC: Program for compiling C programs; default cc
  CXX: Program for compiling C++ programs; default g++
  CFLAGS: Extra flags to give to the C compiler
  CXXFLAGS: Extra flags to give to the C++ compiler
  CPPFLAGS: Extra flags to give to the C preprocessor
  LDFLAGS: Extra flags to give to compilers when they are supposed to invoke the linker (starts with “ -L”)
  LIBS: Libraries to link against
  ```

### If/else condition
  ```
  ifeq ($(var), ok)
  	echo "var equals ok"
  else
  	echo "nope"
  endif
  ```

### Wildcard (%) Operator
It's used to create rules for all files of a specific type. 
  ```
  %.o: %.c
  	$(CC) -c -o $@ $< $(CFLAGS)
  ```

### Example

  ```
  CC=g++
  #compiler flag
  CFLAGS= -g -O3 -Wall -std=c++11

  OBJECTS= common.o functions.o main.o
  BINARY= program

  all: $(BINARY)

  $(BINARY): $(OBJECTS)
  	$(CC) -o $(BINARY) $(OBJECTS) $(CFLAGS)

  %.o: %.cpp
  	$(CC) -c $(CFLAGS) $<

  clean: 
  	rm *.o $(BINARY)
  ```
### Building using the Makefile 
In the main directory that includes source code files and the Makefile: 
```
make
./program
```


```
Written by: Haniye Kashgarani
            Affiliation: University of Wyoming
            ORCID: 0000-0001-6059-1920
            Date: 2023-07-20T19:51:32+00:00
            Github: haniyeka
```