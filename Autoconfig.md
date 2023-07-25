# Creating Autoconfig and Makefile.in for C/C++ program

## Autoconfig
A tool for producing shell scripts that automatically configure software source code packages. It’s part of the GNU build system. 

### Building with Autoconfig
* The configure.ac and Makefile.in are main files when you are creating a build system using Autoconf.
* Autoconfig can automatically create the Makefile

#### configure.ac
* This script describes the configuration requirements, and it is the main input file for autoconf.
* configure.ac consists of several macros that checks for compilers, libraries, system functions, system services, operating system characteristics, etc. 
* The script is written in shell and M4 (macro processing system  like the C preprocessor of steroids)

* Example:
  ```
  AC_INIT(multrixMult, version-0.1)
  AC_MSG_NOTICE([Building fortan version of matrix multiplication])

  AC_LANG(Fortran)
  AC_PROG_FC

  FFLAGS="-O3 -Wall -free"

  AC_SUBST([FFLAGS])

  AC_OUTPUT(Makefile)
  ```
#### Makefile.in
* This script is a template used by the configure script to produce the final Makefile. It contains placeholders for variables to be filled in by configure.

* Example: 
  ```
  #Compiler
  F90=@FC@

  #Compiler flags
  FCFLAGS= @FCFLAGS@

  # final executable file
  BINARY= matrix_mult
  # name of object files
  OBJECTS= matrix_mult.o
  # name of the code files we
  FFILES= matrix_mult.f90

  all: $(BINARY)

  $(BINARY): $(OBJECTS)
  	$(F90) -o $(BINARY) $(OBJECTS)

  $(OBJECTS): $(FFILES)
  	$(F90) -c $(FCFLAGS) $<

  clean:
  	rm *.o $(BINARY)
  ```

* Run this script to produce a configure shell script.
  ```
  autoconf
  ./configure
  make
  ```

### Basic Commands

* M4 Macros and Arguments: Autoconf scripts are written in M4 macro language. Arguments to M4 macros start with [ and ]. For example, AC_INIT([myconfig], [version-0.1]). However, there are special cases to handle these brackets:
  * Quadrigraphs: You can represent brackets in a more reliable way using quadrigraphs. @<:@ stands for [, and @>:@ stands for ].
  * To escape a bracket, double it like this: [[ and ]].
  * changequote(<<, >>): This is used to change the quoting characters to << and >>.
  * It's recommended to avoid [ and ] whenever possible.

* Autoconf Macros: These are commands that start with AC_:
  * AC_INIT([myconfig], [version-0.1]): This initializes Autoconf and sets up some basic information about the package.
  * AC_PROG_CC: Checks for a C compiler.
  * AC_PROG_CXX: Checks for a C++ compiler.
  * AC_LANG([C++]): This sets the language for the checks that follow it.
  * AC_CHECK_HEADERS([iostream]): Checks if certain header files are available on the system.
  * AC_SEARCH_LIBS([deflate]): Checks if certain library files are available on the system.
  * AC_OUTPUT([Makefile]): This is a macro that produces the final output, the Makefile.
* Creating and Using Variables:
  * AC_SUBST(objs, ["$object_files"]): This command is used to fill a variable in Makefile.in and allows you to use it in configure.ac.
* Commenting:
  * dnl: This is used to discard the next line in Autoconf.

```
Written by: Haniye Kashgarani
            Affiliation: University of Wyoming
            ORCID: 0000-0001-6059-1920
            Date: 2023-07-20T19:51:32+00:00
            Github: haniyeka
```