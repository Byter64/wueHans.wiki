# General
CMake is used as the build system generator for the hardware and software stacks. On Linux, you can use Make or Ninja as a build tool. On Windows, Ninja and whatever VisualStudio Code uses behind the scenes has been verified to work. You can start building the project by generating the build files with CMake

Linux:
```sh
mkdir build && cd build
cmake .. # Using standard Make
cmake -G Ninja .. # Or alternatively using Ninja
```

Windows:
kein plan, müssen wir dann nochma gucken

# Hardware
The entire simulation and synthesis toolchain is bundled in the [oss-cad-suite](https://github.com/YosysHQ/oss-cad-suite-build).

## Usage
A typical use case of the build system will be
1. Simulating a design and inspecting the waveform
2. Performing the synthesis with Yosys
3. Executing Place & Route with nextpnr
4. Generating the bitstream with ecppack
5. Sending the bitstream to the ULX3S

Considering the following directory structure:
```sh
cmake_example/
├── CMakeLists.txt
├── regs.sv
├── regs_tb.sv
└── ulx3s.lpf
```

then the build process can be performed with Make by
```sh
mkdir build && cd build
cmake .. # Generating Makefiles
make regs_tb_simulation # Simulation step with Icarus Verilog
make regs_synthesis # Synthesis step with Yosys
make regs_pr # Place & route with nextpnr
make regs_bitstream # Generate bitstream with ecppack
make regs_upload # Send the bitstream to the ULX3S
make regs_flash # Send the bitstream to the ULX3S (Flash memory)
```

You can find all build artifacts in the cmake_example subdirectory in the build directory. So assuming you are in the build directory, you can inspect the waveform using gtkwave with

```sh
gtkwave cmake_example/regs_tb.vcd
```

__Note:__ The build system knows dependencies between the targets. If you want to flash the bitstream, but some source file has changed, then it will perform synthesis, p&r and bitstream generation on its own. Therefore, if you are not debugging something in the synthesis process, you only have to do
```sh
make regs_simulation # Simulating
make regs_upload # Sending to the ULX3S
```
most of the time, the build system does the rest on its own

## Extending the system with own designs
The cmake_example can be used as a starting point to integrate your designs into the system. Generally speaking, you only need to do two things:
1. Ideally, place all your source files in a subdirectory and edit the CMakeLists.txt accordingly
2. Append the HardwareDesign/CMakeLists.txt with your new subdirectory, so the system actually includes it

### Editing the CMakeLists.txt to fit your design
The hardware toplevel CMakeLists defines functions that then define all targets (simulation, synthesis, ...) for every design from those function parameters. In order to integrate your design into the system, you only need to define a CMakeLists that calls the functions for the desired targets.

Two different types of parameters are required:
+ Simulation: The module name of the testbench and a list of all source files that are required for the simulation
+ Synthesis, P&R, ...: The module name of the toplevel module and a list of all source files needed for synthesis

Taking a look at the file for the cmake_example:

```cmake
# Setting some variables
set(testbench "regs_tb")
set(top "regs")

list(APPEND sources_sim
  ${CMAKE_CURRENT_SOURCE_DIR}/regs.sv
  ${CMAKE_CURRENT_SOURCE_DIR}/regs_tb.sv
)

list(APPEND sources_synth
  ${CMAKE_CURRENT_SOURCE_DIR}/regs.sv
)

# Generate the targets
add_simulation(${testbench}, "${sources_sim}")
add_synthesis(${top}, "${sources_synth}")
add_pr(${top})
add_bitstream(${top})
add_flash(${top})
add_upload(${top})
```
one can observe that first both module names are defined as variables, then the lists of source files are created and finally all functions are called. If you want to add your own design, you can copy the function calls and just change the contents of the variables and lists in the beginning, the rest happens inside the functions

### Making it known to the rest of the system
You need to edit the HardwareDesign/CMakeLists.txt. At the end of the file, all subdirectories get included (more specifically: all CMakeLists that are found in those subdirectories)

```cmake
# Adding all subdirectories
add_subdirectory(cmake_example)
# ...
```

# Software
TODO

## Usage
TODO

## Extending the system with own programs
TODO