# Welcome to the wueHans wiki!

This time the documentation is actually in English!!!

# Overview

wueHans is an fpga-based, (as far as possible) open-source video game console made by three students from Würzburg, Germany. This wiki contains information about the project in general. The project itself spans 4 sub-projects (each its own repo): 
- [wueHans repo](https://github.com/Byter64/Hans2) contains the hardware design, bootloader, and some other artifacts
- [Hall repo](https://github.com/Byter64/Hall) contains the Hardware abstraction layer, written in C++
- [Halib repo](https://github.com/Byter64/Halib) (WIP) builds upon Hall and contains a game code library and a Hall implementation for Windows/Linux/Mac, based on Raylib
- [Software Template repo](https://github.com/Byter64/Hans2SoftwareTemplate) contains a ready-to-use software template to develop software for wueHans. It contains Hall and Halib and hides the oddities, that bare-metal software development brings with it

If you want to jump straight into software development, go to the lastly mentioned repo: [https://github.com/Byter64/Hans2/wiki/Developing-Software-for-wueHans](https://github.com/Byter64/Hans2/wiki/Developing-Software-for-wueHans)

You can also check out [Hans-RPG](https://github.com/Byter64/Hans-RPG). It is a game, that I am currently developing for wueHans.

The pages of the systems give you a general overview of how the different systems of wueHans works, in case you want to dive deeper :)

## Architecture
![wueHans11_06](https://github.com/user-attachments/assets/5cf2bf53-6547-41bf-ba8c-bd232c331a11)

## Building The Hardwaredesign of wueHans
### Setup
After you cloned the repo, setup the [build system](https://github.com/Byter64/Hans2/wiki/Hardware-Build-System):
```sh
mkdir build && cd build
cmake -G Ninja ..
```
### Compile Bootloader
You need the bootloader in order to synthesize the hardware design. To compile the bootloader you need clang with the riscv32 bare metal backend.
The compilation of the bootloader is done with the following commands:
```sh
cd build # Go into the build directory of wueHans
ninja Bootloader2.elf
```
### Set Absolute Paths
Yes, we know this is stupid, but we really could not get relative paths in cmake to work in time for Windows and Linux. You need to set the paths in the following files and lines, where v0X is the name of the prototype you want to synthesise (most likely v08_with_APU):
- HardwareDesign/Prototypes/v0X/AXILiteMemory.sv - Line 40
- HardwareDesign/Graphicsystem/Framebuffer.v - Line 19
### Synthesise
Now it is time to synthesise the hardware design. For this you will need the [OSS-CAD Suite](https://github.com/YosysHQ/oss-cad-suite-build). Open the OSS-CAD Suite environment/shell and go into the build directory of wueHans. If you want to build v08_with_APU use one of the following commands:
```sh
ninja prot8_synthesis #Synthesises prot8 only
ninja prot8_upload    #Synthesises, p&r'es, creates bitstream, and uploads prot8 to a connected ecp5
ninja prot8_flash     #Same as upload, but also writes the bitstream into the flash memory. This makes prot8 the default design on the fpga, until you flash the FPGA with another design
```
In order to upload the design, you need an [ulx3s](https://ulx3s.github.io/) (which has an ecp5 FPGA) as this is the board wueHans was designed for. Connect usb1 of the ulx3s to your pc with a data transmitting usb-micro cable. Then execute "ninja prot8_upload" and the bitstream is being uploaded within roughly 55 seconds.

## Startup Sequence
On power-on, the FPGA is initialised with the digital logic. During this step the fast RAM (BRAM) is initialised with the bootloader program. The system then goes in reset state for 256 cycles. After that, the CPU starts executing the bootloader code. The bootloader looks for a *.elf file in the top level directory on the FAT-formatted SD-Card (ExFAT is by the bootloader). If a *.elf was found, it will be loaded into the RAM. After loading, control is given to this loaded program.

> 💡 **_Good To Know_**: The fast RAM can freely be used by programs, as the bootloader is restored on every start-up.

## wueHans Specs
### CPU
- VexRiscv
- ISA: RISCV32imf
- 4 kB Instruction Cache
- 4 kB Data Cache

### Graphics
- Resolution: 200x400 pixels
- 16-Bit colours (R5G5B5A1)
- spritebased
- Supports: colour tables, mirroring, integer/fraction-based scaling

### Audio
- Sample rate: 32 kHz
- Bitdepth: 16 Bit
- Stereo and Mono
- 4 to 8 channels (depending on the amount of stereo channels you want to have)

### Memory
- 32 kB fast RAM (SRAM)
- 32 MB normal RAM (SDRAM)
- up to 2 GB SD-Card

### Miscellaneous
- Input: 2 SNES Controller (theoretically, the controller module can be replaced by anything else, but we decided to use some oldscool controllers)
- Automatic loading of a .elf file on startup from the SD-Card
- fat file system support
- Everything clocked at 50 MHz