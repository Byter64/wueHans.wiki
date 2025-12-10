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
cd build
ninja Bootloader2.elf
```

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