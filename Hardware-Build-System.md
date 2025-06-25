# General
This page describes the build system that is used for  developing the digital logic. If you are looking for the software build system, look here: [https://github.com/Byter64/Hans2/wiki/Developing-Software-for-wueHans](https://github.com/Byter64/Hans2/wiki/Developing-Software-for-wueHans)

CMake is used as the build system generator for the hardware and software stacks. Ninja is used as the build tool itself. To build the project, you first have to invoke CMake once to generate the build files. 

Typical use cases include:
1. Simulating a design and inspecting the waveform
2. Performing the synthesis with Yosys
3. Executing Place & Route with nextpnr
4. Generating the bitstream with ecppack
5. Sending the bitstream to the ULX3S

Start with running the following in the root directory (called Hans2 by default):

```sh
mkdir build && cd build
cmake -G Ninja ..
```

# Hardware
The entire simulation and synthesis toolchain is bundled in the [oss-cad-suite](https://github.com/YosysHQ/oss-cad-suite-build).

## Usage
Considering the following directory structure:
```sh
cmake_example/
├── CMakeLists.txt
├── regs.sv
├── regs_tb.sv
└── ulx3s.lpf
```

then the build process is performed by calling any of the following in the build directory:
```sh
ninja regs_simulation # Simulation step with Icarus Verilog
ninja regs_synthesis # Synthesis step with Yosys
ninja regs_pr # Place & route with nextpnr
ninja regs_bitstream # Generate bitstream with ecppack
ninja regs_upload # Send the bitstream to the ULX3S
ninja regs_flash # Send the bitstream to the ULX3S (Flash memory)
```

Each of these will generate the target appropriate to the target name. You can find all build artifacts in the cmake_example subdirectory in the build directory. So assuming you are in the build directory, you can inspect the waveform using gtkwave with

```sh
gtkwave cmake_example/regs_tb.vcd
```

__Note:__ The build system knows dependencies between the targets. If you want to flash the bitstream, but some source file has changed, then it will perform synthesis, p&r and bitstream generation on its own. Therefore, if you are not debugging something in the synthesis process, you only have to do
```sh
ninja regs_simulation # Simulating
ninja regs_upload # Sending to the ULX3S
```
most of the time, the build system does the rest on its own.

## Extending the System With Own Designs
The cmake_example can be used as a starting point to integrate your designs into the system. Generally speaking, you only need to do three things:
1. Ideally, place all your source files in a subdirectory
2. Write a CMakeLists.txt that describes the design 
3. Add your new subdirectory to the HardwareDesign/CMakeLists.txt, so the system actually includes it

### Placing the files in a new subdirectory
Create a new directory under HardwareDesign/ and place all Verilog/SytemVerilog files that your design needs there

### Writing the corresponding CMakeLists.txt
The hardware toplevel CMakeLists defines two functions that then define all targets (simulation, synthesis, ...) for every design from those function parameters. In order to integrate your design into the system, you only need to define a CMakeLists.txt that calls the functions for the desired targets.

Five different variables are required:
+ **name**: The name for the project. This will be used to name the produced targets. It can be arbitrary, but must be unique for the entire repo
+ **testbench**: The module name of the testbench
+ **top**: The module name of the toplevel module for synthesis
+ **sources_sim**: List of all SystemVerilog files required for simulation
+ **sources_synth**: List of all SystemVerilog files required for synthesis

The CMakeList for this example looks like this:

```cmake
# Define the name for the targets (must be unambiguous)
set(name "regs")

# Define variables for simulation
set(testbench "regs_tb")
list(APPEND sources_sim
  ${CMAKE_CURRENT_SOURCE_DIR}/regs.sv
  ${CMAKE_CURRENT_SOURCE_DIR}/regs_tb.sv
)

# Define variables for synthesis
set(top "regs")
list(APPEND sources_synth
  ${CMAKE_CURRENT_SOURCE_DIR}/regs.sv
)

# Generate the targets from the variables
add_simulation(${name}, ${testbench}, "${sources_sim}")
add_synthesis(${name}, ${top}, "${sources_synth}")
```

First, all variables are defined and then all functions are called. If you want to add your own design, you can copy the function calls and just change the contents of the variables and lists in the beginning, the rest happens inside the functions.

__Note__: If you want to run multiple testbenches for the design, then you just have to call _add_simulation_ multiple times with the two parameters set accordingly. However, be sure to reset the variable **sources_sim** by calling
```cmake
unset(sources_sim)
```
before defining your second testbench setup. The same applies to the synthesis.

### Making it known to the rest of the system
You need to edit the HardwareDesign/CMakeLists.txt. At the end of the file, all subdirectories get included:

```cmake
# ...
# Adding all subdirectories
add_subdirectory(cmake_example)
# ...
```

## Overview of all targets
You can get a list of all targets by running
```sh
ninja help
```

# Software
TODO

## Usage
TODO

## Extending the system with own programs
TODO