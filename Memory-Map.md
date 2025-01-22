## Memory (SDRAM)

## Graphic System
### GPU
| Address    | Size | Name          	| Read/Write? | Description |
|   :-       | :-   | :-              	|  :-:        | :-          |
| 0x????0000 | 4    | IMAGE_START  		| W | The first address of the image |
| 0x????0004 | 2    | IMAGE_X 			| W | The x offset of the excerpt within the image |
| 0x????0006 | 2    | IMAGE_Y 			| W | The y offset of the excerpt within the image |
| 0x????0008 | 2    | IMAGE_WIDTH 		| W | The width of the image |
| 0x????000A | 2    | EXCERPT_WIDTH   	| W | The width of excerpt within the image |
| 0x????000C | 2    | EXCERPT_HEIGHT  	| W | The height of the excerpt within the image |
| 0x????000E | 2    | SCREEN_X        	| W | The x position at which the top left of the excerpt will be drawn |
| 0x????0010 | 2    | SCREEN_Y        	| W | The y position at which the top left of the excerpt will be drawn |
| 0x????0012 | 2    | CLEAR_COLOR 		| W | Color to which every pixel will be set |
| 0x????0014 | 1    | COMMAND_DRAW    	| W | Commands the GPU to draw |
| 0x????0015 | 1    | COMMAND_CLEAR   	| W | Commands to the GPU to clear |
| 0x????0016 | 1    | IS_BUSY     		| R | If != 0 GPU will ignore any commands |

### Other
| Address    | Size | Name             | Read/Write? | Description |
|   :-       | :-   | :-               |  :-:        | :-          |
| 0x????0100 | 1    | SWAP_BUFFERS     | W | Any write to this swaps the buffers |
| 0x????0101 | 1    | IS_V_SYNCED      | W | If set to != 0, the buffer swap will wait until V-Synchronisation happens, if == 0, the swap will happen immediately |

## Audio System
## Controller
## Timer
## Clock
| Address    | Size | Name             | Read/Write? | Description |
|   :-       |  :-   | :-               |  :-:        | :-          |
| 0x????0000 |  8   | CLOCK            |       R     | A 64-bit system clock. Can be read with offset 0-4 to trade off precision to duration |
| 0x????0008 |  4   | CLOCK_RATE       |       R     | The clock rate of the clock |
## Memory (SDCard)