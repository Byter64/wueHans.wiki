# Building wueHans for the ulx3s Board
### Setup
After you cloned the wueHans repo ("Hans2"), setup the [build system](https://github.com/Byter64/Hans2/wiki/Hardware-Build-System):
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
### Synthesize
Now it is time to synthesise the hardware design. For this you will need the [OSS-CAD Suite](https://github.com/YosysHQ/oss-cad-suite-build). Open the OSS-CAD Suite environment/shell and go into the build directory of wueHans. If you want to build v08_with_APU use one of the following commands:
```sh
ninja prot8_synthesis #Synthesises prot8 only
ninja prot8_upload    #Synthesises, p&r'es, creates bitstream, and uploads prot8 to a connected ecp5
ninja prot8_flash     #Same as upload, but also writes the bitstream into the flash memory. This makes prot8 the default design on the fpga, until you flash the FPGA with another design
```
In order to upload the design, you need an [ulx3s](https://ulx3s.github.io/) (which has an ecp5 FPGA) as this is the board wueHans was designed for. Connect usb1 of the ulx3s to your pc with a data transmitting usb-micro cable. Then execute "ninja prot8_upload" and the bitstream is being uploaded within roughly 55 seconds.

# (WIP) Building wueHans for the IHP's SG13CMOS process
It is highly recommended to use a UNIX based operating system. If you are on windows, you should use the windows subsystem linux (wsl). Follow the NIX based installation

## Install WSL (Windows only)
```sh
winget install -e --id Microsoft.WSL
```
Restart your PC
```sh
wsl --install Ubuntu
```
Now, restart your PC and open Ubuntu afterwards. Follow the next steps in the ubuntu terminal
## The IHP Librelane template
1. Install make: ```sudo apt install make```
1. Install [Nix](https://librelane.readthedocs.io/en/latest/installation/nix_installation/installation_win.html#installing-nix).
1. Close and open Ubuntu
1. Clone the [ihp librelane template](https://github.com/IHP-GmbH/ihp-sg13g2-librelane-template) and follow the readme.