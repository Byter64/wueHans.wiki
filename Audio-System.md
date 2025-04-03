# General
Hans2 supports stereo audio with a sample rate of 32 kHz and 16-Bit depth. It has 8 independent mono channels, which can freely be bundled in pairs of two to form a stereo pair. In addition to a global volume parameter, each channel also has its own volume parameter. Lastly, Hans2 has an analog volume knob.

Through an AXI-Lite interface, the CPU can communicate with the audiosystem. The audiosystem will fetch the needed audiodata for each channel through another AXI-Lite interface that connects to memory.

# Digital Specification
The digital specification contains everything that happens on the FPGA, that is the data fetching, mixing of data and transmitting it via I²S to the DAC.

## Channel
A channel is a unit, that can handle exactly one stream of audio data. This stream can either stem from a WAV-like file that only contains a single mono audio stream, or a single stereo stream. In case of a stereo stream, the channel's ISMONO and ISRIGHT attributes must be correctly set, so that the channel automatically fetches only data from either the left or the right audio stream.

STARTADDRESS must be set to the first memory address of the first entry of the audiostream, while SAMPLECOUNT must be set to the amount of samples in this stream. If a stream is stereo, SAMPLECOUNT must be set to the number of samples per channel. A channel can be started and paused by setting ISPLAYING. A channel is also paused when it reaches the end of the stream, i.e. when SAMPLECOUNT == CURRENTPOSITON. A channel can automatically loop over a given part of a stream by setting ISLOOPING, LOOPSTART and LOOPEND accordingly. Notice, that LOOPEND must be less or equal to SAMPLECOUNT, otherwise the channel will stop playing when reaching SAMPLECOUNT. Lastly, CURRENTPOSITION can be directly set in order to jump through the audiostream and LASTSAMPLE can be set to override the lastly read sample. Notice, that the data that the channel outputs is the last sample.

The last two mentioned features enable more advanced audio effects. For example, by pausing a channel (ISPLAYING <= 0), passing the audio stream through the CPU, to add audio effects to the stream, and then writing each edited sample onto LASTSAMPLE.

The volume of a channel can be set through the attribute VOLUME. This attribute is an 8-Bit unsigned fixed point number, with 1 bit left of the comma and 7 bit right of the comma. This allows the volume to have a value between ]1.9921875;0]. It follows, that the **actual scaling factor = volume >> 7 = volume / 128**.
|logic[7:0] volume | actual scaling factor |
| - | - |
| 0 | 0 |
| 64 | 0.5 |
| 128 | 1.0 |
| 255 | ~2.0 |

```systemverilog
module Channel (
...
logic[31:0] startDataAddress = 0;  
logic[23:0] sampleCount = 0;
logic[23:0] loopStart = 0;
logic[23:0] loopEnd = 0;

logic[23:0] currentPosition = 0;
logic[15:0] lastSample = 0;
logic[7:0] volume = 128;

logic isLooping = 0;
logic isMono = 1;
logic isRight = 0;
logic isPlaying = 0;
...
```

## Audiossytem
The audiosystem contains 8 channels and manages those. It takes in the commands from the CPU, fetches data from the memory for the channels, mixes all channels together and feeds the I²S connection to the DAC.

/* TODO: write the register table with the addressable registers of the audiosystem */

The audiosystem also has a global volume that works the exact same as the volume of the channels, but applies to the master mix, i.e. to all channels.

The audiosystem can be controlled by first setting the REGISTERSELECT and REGISTERDATA register. REGISTERSELECT dictates the register that will be written to, which can be one of the below values. Be aware, that only the volume register has a global counterpart, whereas all other registers all local to each channel. Secondly, REGISTERDATA is set to the data that will be written to the selected register. Upon setting bits in CHANNELSELECT high, the given data will be taken for the given register. CHANNELSELECT functions as a selection mask, where bits [7:0] correspond to one channel each, and bit 8 corresponds to global registers. Be aware, that as long as a bit in CHANNELSELECT is high, the according register will be overwritten by REGISTERDATA.

Each bit in SELECT[7:0] resembles one channel and SELECT[8] resembles the audiosystem. 1 means, the corresponding channel/audiosystem is selected, 0 means it is unselected. 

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
