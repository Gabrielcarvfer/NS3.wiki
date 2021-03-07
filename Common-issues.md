# Common issues

### 1.  Broken headers during CMake configuration
Cotire headers won't be found by CLion and other IDEs and will cause warning messages, even though headers will be built along with the compilation targets (libraries and executables).

### 2.  Running on WSLv1 causes int64x64 tests to fail
WSLv1 has a problem rounding numbers. Long double uses 80 bit floating-point in Linux while Windows uses 64 bit. 
https://github.com/microsoft/WSL/issues/830

### 3.  CLion refuses to redirect standard output and error output to files (`> log.txt 2>&1`)
CLion has not fixed this issue yet, and probably won't. You can workaround this by opening the terminal tab at the bottom of clion and running the program from there.
https://youtrack.jetbrains.com/issue/CPP-3379
