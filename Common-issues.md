### 1.  Broken headers during CMake configuration

Cotire headers won't be found by CLion and other IDEs and will cause warning messages, even though headers will be built along with the compilation targets (libraries and executables).


### 2.  Running on WSLv1 causes int64x64 tests to fail when using `set(INT64X64 "DOUBLE")`

WSLv1 has a problem rounding numbers. 
Long double uses 80 bit floating-point in Linux while Windows uses 64 bit. 
https://github.com/microsoft/WSL/issues/830


### 3.  Can't use `set(INT64X64 "128")` on Windows

MSVC doesn't support 128 bit soft operations, which is weird since they support 128 bit numbers... 
Clang does support, but didn't expose them https://reviews.llvm.org/D41813


### 4.  CLion refuses to redirect standard output and error output to files (`> log.txt 2>&1`)

CLion has not fixed this issue yet, and probably won't. 
You can workaround this by opening the terminal tab at the bottom of clion and running the program from there.
https://youtrack.jetbrains.com/issue/CPP-3379

### 5. While using Microsoft tools, things end up in the wrong place even though `CMAKE_LIBRARY_OUTPUT_DIRECTORY`, `CMAKE_RUNTIME_OUTPUT_DIRECTORY` and `CMAKE_HEADER_OUTPUT_DIRECTORY` are properly configured

MSFT tools are "special" and need some reassurance you really mean what you already explicitly configured.

```if(MSVC)
#Is that so hard not to break people's CI, MSFT?
#Why would you output the targets to a Debug/Release subfolder? Why?
foreach( OUTPUTCONFIG ${CMAKE_CONFIGURATION_TYPES} )
    string( TOUPPER ${OUTPUTCONFIG} OUTPUTCONFIG )
    set( CMAKE_RUNTIME_OUTPUT_DIRECTORY_${OUTPUTCONFIG} ${CMAKE_RUNTIME_OUTPUT_DIRECTORY} )
    set( CMAKE_LIBRARY_OUTPUT_DIRECTORY_${OUTPUTCONFIG} ${CMAKE_LIBRARY_OUTPUT_DIRECTORY} )
    set( CMAKE_ARCHIVE_OUTPUT_DIRECTORY_${OUTPUTCONFIG} ${CMAKE_ARCHIVE_OUTPUT_DIRECTORY} )
endforeach( OUTPUTCONFIG CMAKE_CONFIGURATION_TYPES )
endif()```
