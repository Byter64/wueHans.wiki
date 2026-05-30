# General
wueHans supports sprite-based graphics. The graphicsystem only supports the colour format 5R5G5B1A, and has the following features:
- Draw images
- Draw rectangles with constant colour
- Scale images in integer and fractional steps (..., 1/4, 1/3, 1/2, 1, 2, 3, 4, ...)
- Flip images
- A colour table memory with 2048 entries
- colour indexing with indices in the size of: 1, 2, 4, 8, 16 Bit
- double buffered framebuffer

# Registers

| Register Name| Offset | Read/Write | Description |
| :-             | :-:          | :-: |   :-        |
| IMAGE_START              | 0  | R/W | The address of the first pixel of the image in memory |
| IMAGE_X                  | 4  | R/W | The x offset of the excerpt in pixels |
| IMAGE_Y                  | 8  | R/W | The y offset of the excerpt in pixels |
| IMAGE_WIDTH              | 12 | R/W | The width of the image in pixels |
| IMAGE_SCALE_X            | 16 | R/W | The scale in x direction. Negative values represent fractions. e.g.: -5 <=> 1/5 |
| IMAGE_SCALE_Y            | 20 | R/W | The scale in y direction. Negative values represent fractions. e.g.: -5 <=> 1/5 |
| IMAGE_FLIP_X             | 24 | R/W | If true, the image is flipped in x direction |
| IMAGE_FLIP_Y             | 28 | R/W | If true, the image is flipped in y direction |
| COLOR_TABLE_TYPE         | 32 | R/W | Determines if data read from memory should be interpreted as color or as index into the colour table. Also determines the index's size |
| COLOR_TABLE_OFFSET       | 36 | R/W | The start address of your colour table in the colour table memory |
| EXCERPT_WIDTH            | 40 | R/W | The width of the excerpt from the image that is drawn |
| EXCERPT_HEIGT            | 44 | R/W | The height of the excerpt from the image that is drawn |
| SCREEN_X                 | 48 | R/W | The x position of the top left corner of the drawn graphic |
| SCREEN_Y                 | 52 | R/W | The y position of the top left corner of the drawn graphic |
| GPU_DRAW_COLOR           | 56 | R/W | The colour for drawing, if selected as colour source |
| GPU_DRAW_SHAPE           | 60 | R/W | UNUSED |
| GPU_DRAW_COLOR_SOURCE    | 64 | R/W | The source of the colours for the graphic. Can be either memory or the colour in GPU_DRAW_COLOR |
| GPU_COMMAND_DRAW         | 68 | R/W | If set, GPU will start drawing according to the values in the registers. GPU_IS_BUSY is set to high until it finished |
| GPU_IS_BUSY              | 72 | R   | True, if GPU is busy. GPU will ignore draw calls while it is busy |
| GPU_VSYNC                | 76 | R   | True, if vsync is currently high |
| GPU_HSYNC                | 80 | R   | True, if hsync is currently high |
| GPU_COMMAND_SWAP_BUFFERS | 84 | R/W | If set, the two framebuffers will be swapped |

# Drawing
## Concept
The GPU mainly works as a memory copy unit with graphic specific extensions. It draws (i.e. copies) a rectangular excerpt from a given image in memory, into the framebuffer (see images below). After all needed registers are set for drawing, COMMAND_DRAW needs to be set to a value != 0 (Note that COMMAND_DRAW does not need to be set to 0 before issueing a second draw call. The hardware does that automatically). The GPU will start executing the draw call and IS_BUSY == 1 until the GPU finished the draw call. While drawing, the GPU ignores new draw calls. Changing the registers while the GPU is processing a draw call creates **undefined behaviour**. 

The graphic system has two framebuffers. One is always sent to the monitor, while the other is always written to by the GPU. When all draw calls for one frame are finished, these buffers need to be swapped by setting COMMAND_SWAP_BUFFERS to a value != 0 (Note that COMMAND_DRAW does not need to be set to 0 before issueing a second draw call. The hardware does that automatically). This tells the graphic system, that on the next vsync, the framebuffers will be swapped, so that the newly drawn frame will be shown.

## Scale
Scale is neither applied to the offset of the excerpt within the image nor to the width and height of the excerpt. Scale is only applied to the excerpt itself.

## Drawing sprites (default)

<img width="865" height="517" alt="grafik" src="https://github.com/user-attachments/assets/02bca9f7-4682-47d4-8c1b-1af1bee5a9f3" />
<img width="622" height="422" alt="grafik" src="https://github.com/user-attachments/assets/7b255be4-2039-4d8b-b6ab-6e4ed5011856" />

In addition to the basic registers concept, the GPU can also draw the excerpt scaled (IMAGE_SCALE_X, IMAGE_SCALE_Y) and flipped (IMAGE_FLIP_X, IMAGE_FLIP_Y). As scaling happens without any resampling, the image can only be upscaled in integers and downscaled in fractions of integers in the form 1/x.



## Colour Tables
The GPU supports directly writing the image data into the framebuffer (default), as well as using colour tables. In this case, the colour values in the image are reinterpreted as a pointer into the colour table memory. The colour table memory has 2048 addresses with its base address shown in the [memory map](https://github.com/Byter64/Hans2/wiki/Memory-Map). Each entry contains one 16-Bit colour. These entries can be edited directly with the CPU. If COLOUR_TABLE_TYPE is set to one of the colour table modes other then NONE, the GPU will make an extra step in the rendering process in order to fetch the colour from the colour table memory. The bit depth of the image determines the number of colour table entries, that can be accessed. COLOUR_TABLE_OFFSET is an offset, that the GPU adds onto the image data, when accessing the colour table memory. This way, different colour tables can be stored in the colour table memory, while using smaller BIT_x modes for the images.

| COLOUR_TABLE_TYPE | Value | Description |
| :-: | :- | :- |
| NONE  |  0 | Colour table is disabled. The image data is drawn directly to the framebuffer |
| BIT_1 | 33 | Interprets the image data as array of 1-Bit indices into a colour table |
| BIT_2 | 34 | Interprets the image data as array of 2-Bit indices into a colour table |
| BIT_4 | 36 | Interprets the image data as array of 4-Bit indices into a colour table |
| BIT_8 | 40 | Interprets the image data as array of 8-Bit indices into a colour table |
| BIT_16| 48 | Interprets the image data as array of 16-Bit indices into a colour table |

## Constant Colour
The GPU can also, instead of taking the image data from the memory, draw a single colour. To enable this mode, DRAW_COLOUR_SOURCE has to be set to COLOUR.

| DRAW_COLOUR_SOURCE | Value | Description |
| :-: | :- | :- |
| MEMORY |  0 | The source of the data is the memory (default draw mode) |
| COLOUR |  1 | The source of the data is DRAW_COLOUR (constant colour) |

## Shapes
Different shapes are currently not supported and DRAW_SHAPE is ignored. The only valid shape is a rectangle. However, the GPU is is built in such a way, that it should be easy to expand it. ;)


| DRAW_SHAPE (UNUSED) | Value | Description |
| :-: | :- | :- |
| RECTANGLE |  0 | The drawn shape is a rectangle |
| LINE      |  1 | The drawn shape is a line (not implemented) |

# Further References
If you are still unsure, how to work with the graphic system, you can have a look at the following files:
- [Video.h](https://github.com/Byter64/Hall/blob/main/include/Hall/Video.h) and [Video.cpp](https://github.com/Byter64/Hall/blob/main/source/wueHans/Video.cpp): C++ code that exposes the GPU registers to code
- [GraphicSystem.sv](https://github.com/Byter64/Hans2/blob/main/HardwareDesign/Graphicsystem/GraphicSystem.sv) and [GPU.sv](https://github.com/Byter64/Hans2/blob/main/HardwareDesign/Graphicsystem/GPU.sv): The hardware source files for the graphic system and the GPU