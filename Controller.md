# General
We reused the controllers from the original SNES. wueHans has 2 SNES controllers connected. Reading the corresponding memory register of a controller yields a bitstring, where each bit stands for one button state (see Button Order). 1 means the button is held down, 0 means the button is not held down.

## Registers

| Register Name| Offset | Read/Write | Description |
| :-             | :-:          | :-: |   :-        |
| CONTROLLER_0  | 0  | R | The button states of the first controller |
| CONTROLLER_1  | 2  | R | The button states of the second controller |

## Button Order

| Button | Bit index|
| :-        | :-:  |
| B | 0  |
| Y | 1  |
| Select  | 2  |
| Start | 3  |
| Up | 4  |
| Down | 5  |
| Left | 6  |
| Right | 7  |
| A | 8  |
| X | 9  |
| L | 10  |
| R | 11  |