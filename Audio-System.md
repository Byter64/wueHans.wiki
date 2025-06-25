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
| IDLE           | 0  | Global | At this address, nothing will happen |
| STARTADDRESS   | 4  | Local  | The address of the first sample of the audio data, that this channel plays |
| SAMPLECOUNT    | 8  | Local  | The number of samples (PER CHANNEL!)  |
| LOOPSTART      | 12 | Local  | The sample index, to which the channel will jump after it reached LOOPEND |
| LOOPEND        | 16 | Local  | The sample index, after which the channel will jump to LOOPSTART |
| CURRENTPOSITION| 20 | Local  | The sample index of the sample that is currently omitted by the channel |
| LASTSAMPLE     | 24 | Local  | The dry sample that is currently omitted by the channel |
| VOLUME         | 28 | Local  | The volume of the channel |
| ISLOOPING      | 32 | Local  | If true, the channel will jump to LOOPSTART after it reached LOOPEND |
| ISPLAYING      | 36 | Local  | If true, the channel's output is added to the final mix and the channel moves to the next sample each 32 kHz |
| ISMONO         | 40 | Local  | If true, this channel plays a mono audio Else it is part of a stereo pair |
| ISRIGHT        | 44 | Local  | If true, it is the right channel of the stereo pair. Else it is the left channel |
| GLOBAL_VOLUME  | 48 | Local  | The volume of the final mix. This is applied, after the channel volumes|
| CHANNEL_SELECT | 52 | Local  | A bit mask, that selects which channels are affected by local register writes. bit 0 refers to channel 0, bit 7 to channel 7 |

> 💡 **_Good To Know_**: SAMPLECOUNT is always calcaluted by: time in seconds * 32000 Hz
> 💡 **_Good To Know_**: If a channel does not loop and reached SAMPLECOUNT, it will automatically pause itself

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
