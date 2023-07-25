# Creating CMake for C/C++ or Fortran Code

## CMake
CMake is an open-source build tool used to control the program compilation. 
CMake uses scripts (named CMakeLists.txt) to generate build systems.
Building using CMake, generates native Makefiles or project files for your development environment.

### How to build with CMake
* Create a file named "CMakeLists.txt"
* Example:
  ```
  cmake_minimum_required(VERSION 3.10)  # CMake version check
  project(hello_world)                  # Create project "hello_world"
  set(CMAKE_CXX_STANDARD 11)            # Enable c++11 standard

  # Add main.cpp file of project root directory as source code
  add_executable(hello_world main.cpp)  
  ```
* Building: 
  ```
  mkdir build
  cd build
  cmake ..
  make
  ./hello_world
  ```

### Some useful commands
* Set the minimum cmake version: 
  ```
  cmake_minimum_required(VERSION 3.10)
  ```
* Set name for project: 
  ```
  project(Tutorial)
  ```
* Set standard library: 
  ```
  set(CMAKE_CXX_STANDARD 11)
  set(CMAKE_CXX_STANDARD_REQUIRED True)
  ```
* option() function in CMake is used to declare a cache variable that is a boolean.
  ```
  option(USE_MYMATH "Use tutorial provided math implementation" ON)
  ```
* If else condition:
  ```
  if(USE_MYMATH)
    message("Using my math library.")
    # further instructions
  elseif(USE_THEIRMATH)
    message("Using their math library.")
    # further instructions
  else()
    message("Not using any specific math library.")
    # further instructions
  endif()
  ```
* Add directory to the build process: 
  ```
  add_subdirectory(MathFunctions)
  ```
* This line adds MathFunctions to the list variable EXTRA_LIBS. The EXTRA_LIBS can be used later in the code.
  ```
  list(APPEND EXTRA_LIBS MathFunctions)
  ```
* This line adds the path to the MathFunctions directory to the EXTRA_INCLUDES list.
  ```
  list(APPEND EXTRA_INCLUDES "${PROJECT_SOURCE_DIR}/MathFunctions")
  ```
* Configure a header file to pass some of the CMake settings:
  ``` 
  configure_file(TutorialConfig.h.in TutorialConfig.h)
  ```
* Make the executable file: 
  ```
  add_executable(Tutorial tutorial.cxx)
  ```
* Specify which libraries an executable target should link against.
  ```
  target_link_libraries(Tutorial PUBLIC ${EXTRA_LIBS})
  ```
* Add a binary tree to the search path for include files:
  ```
  target_include_directories(Tutorial PUBLIC "${PROJECT_BINARY_DIR}"): 
  ```
* Enabling Fortran language: 
  ```
  enable_language(Fortran)
  ```
* Finding files with pattern using "glob":
  ```
  file(GLOB SOURCES *.f90)
  ```

```
Written by: Haniye Kashgarani
            Affiliation: University of Wyoming
            ORCID: 0000-0001-6059-1920
            Date: 2023-07-20T19:51:32+00:00
            Github: haniyeka
```
