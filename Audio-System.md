# General
Hans2 supports stereo audio with a sample rate of 32 kHz and 16-Bit depth.

# Logic
*Still in progress*

# Electronics
The FPGA emits the audio via an I²S interface. This I²S signal is received by a small pcb, of which the main component is the **PCM5102a** chip. This chip is a DAC, that outputs line-level analog stereo audio with a maximum Vrms of 2.0. In order to amplify the signal to speaker-level, a **PAM8403** board is used. Because the 2 Vrms of the PCM5102a generated a lot of clipping, a 220 kΩ resistor on the left and right signal each is used to trim down the line-level further. The PAM8403 is a digital amplifier, that does **not** need a low pass filter afterwards, so the loudspeakers are directly connected to the amplifyer with only a potentiometer sitting in between. This potentiometer is the end-user controller for the master volume. The potentiometer has a span from 0-2 kΩ.

## Top-Level Schematic
Taken from the kicad schematics
![Main-Audiosystem](https://github.com/user-attachments/assets/d857a250-ebce-452f-a806-11f66c870360)
