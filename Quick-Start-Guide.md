# Relay software stack
The relay software project is available on this page :                                                  
By default the Makefile is configured in Relay Mode for running over a STMicroelectronics Discovery Kit CMWX1ZZABZ.

To compile the source code , you have to install the free gcc-arm-none-eabi package (working both on linux and windows : [https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads](https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads)).

Compile source code : ` make clean all `
The Binary file is available in the repository /build/MiniMouse.bin 
# Sensor software stack
The Sensor Code is also available at the same place.
To switch from relay code to sensor code you have to select a compilation option in the Makefile (set variable `RELAY to 0`).
Compile source code : ` make clean all `
The Binary file is available in the repository /build/MiniMouse.bin 
# MakeFile  Options

