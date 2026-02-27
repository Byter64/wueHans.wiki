# General
WueHans has all peripherals mapped onto the memory (see the memory map below). Every memory (SDRAM, SRAM and SD-Card) can be accessed directly through reading and writing. However, it is adviced to only do that, when you know what you are doing. 

For accessing the peripherals, check their corresponding wiki pages for an overview of their registers.

# Memory Map

| Start    | End          |  Name          	|    Size  in Bytes    |
|   :-       | :-         |  :-          	|       :-             |
| 0x00000000 | 0x01FFFFFF |  SDRAM |                2<sup>25</sup>     |
| 0x02000000 | 0x020000FF |  Graphicsystem|         2<sup>8</sup>      |
| 0x02000100 | 0x020001FF |  Audiosystem|           2<sup>8</sup>      |
| 0x02000200 | 0x020002FF |  Controller     |       2<sup>8</sup>      |
| 0x02000300 | 0x020003FF |  Counter   	|           2<sup>8</sup>      |
| 0x02000400 | 0x020007FF |  Configuration Memory|  2<sup>10</sup>     |
| 0x02002000 | 0x02002FFF |  Colour Table |         2<sup>12</sup>     |
| 0x02010000 | 0x02017FFF |  Bootloader/Fast RAM |  2<sup>15</sup>     |
| 0x80000000 | 0xFFFFFFFF |  SD-Card        	|   2<sup>31</sup>     |

