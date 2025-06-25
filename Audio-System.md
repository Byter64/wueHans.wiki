# General
wueHans supports stereo and mono audio, but is limited to a sample rate of 32 kHz and i bitdepth of 16 Bit. It has 8 independent mono channels, which can freely be paired to form stereo pairs. In addition to a global volume parameter, each channel also has its own volume parameter. Lastly, wueHans has an analog volume knob.

The CPU communicates through the memory map with the audiosystem, while the audiosystem will autonomously read the needed audiodata for each channel from memory. (See: [Memory-Map](https://github.com/Byter64/Hans2/wiki/Memory-Map))

## Registers
The registers of the audiosystem must be written to by the CPU. This can be done by simply writing to an address: audiosystem base address + register offset.

There are 2 types of registers:
- Local: These exist per channel
- Global: These exist only once
The register channel_select takes a special role in here, because it selects the channels, to which the given data is written. If channel 2 and 4 e.g. are selected, and the (local!) volume register is written to, only the volume for channel 2 and 4 will be changed, while the volume for the other channels stay untouched.


| Register Name| Offset | Type | Description |
| :-   | :-:     | :- | :-           |
| IDLE | 0  | Global | At this address, nothing will happen |
| IDLE | 0  | Global | At this address, nothing will happen |
| IDLE | 0  | Global | At this address, nothing will happen |
| IDLE | 0  | Global | At this address, nothing will happen |
| IDLE | 0  | Global | At this address, nothing will happen |
| IDLE | 0  | Global | At this address, nothing will happen |
| IDLE | 0  | Global | At this address, nothing will happen |
| IDLE | 0  | Global | At this address, nothing will happen |
| IDLE | 0  | Global | At this address, nothing will happen |
| IDLE | 0  | Global | At this address, nothing will happen |


```Systemverilog
typedef enum logic[3:0] {
    IDLE                = 0,
    SET_STARTADDRESS    = 1,
    SET_SAMPLECOUNT     = 2,
    SET_LOOPSTART       = 3,
    SET_LOOPEND         = 4,
    SET_CURRENTPOSITION = 5,
    SET_LASTSAMPLE      = 6,
    SET_VOLUME          = 7,
    SET_ISLOOPING       = 8,
    SET_ISPLAYING       = 9,
    SET_ISMONO          = 10,
    SET_ISRIGHT          = 11
} ChannelSettings;
```

# Analog Specification
The FPGA emits the audio via an I²S interface to a PCM5102A-board, which converts the digital signal to an analog one. The analog signal is given to a PAM8403-Board that amplifies the analog signal. The amplifiers stereo output is routed through a dual channel potentiometer for volume control and connected to two 8 Ω, 0.5 W, 18 mm loudspeakers.


## Top-Level Schematic
Taken from the kicad schematics:
![Main-Audiosystem](https://github.com/user-attachments/assets/d857a250-ebce-452f-a806-11f66c870360)
