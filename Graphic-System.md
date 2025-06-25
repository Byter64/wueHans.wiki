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

| Register Name| Offset | Description |
| :-             | :-:     |   :-        |
| IMAGE_START              | 0  | The address of the first pixel of the image |
| IMAGE_X                  | 4  | The x offset of the excerpt |
| IMAGE_Y                  | 8  | The y offset of the excerpt  |
| IMAGE_WIDTH              | 12 | The width of the image |
| IMAGE_SCALE_x            | 16 | The scale in x direction. Negative values represent fractions. e.g.: -5 <=> 1/5 |
| IMAGE_SCALE_Y            | 20 | The scale in y direction. Negative values represent fractions. e.g.: -5 <=> 1/5 |
| IMAGE_FLIP_X             | 24 | If true, the image is flipped in x direction |
| IMAGE_FLIP_Y             | 28 | If true, the image is flipped in y direction |
| COLOR_TABLE_TYPE         | 32 | Determines if data read from memory should be interpreted as color or as index into the colour table. Also determines the index's size |
| COLOR_TABLE_OFFSET       | 36 | The start address of your colour table in the colour table memory |
| EXCERPT_WIDTH            | 40 | The width of the excerpt from the image that is drawn |
| EXCERPT_HEIGT            | 44 | The height of the excerpt from the image that is drawn |
| SCREEN_X                 | 48 | The x position of the top left corner of the drawn graphic |
| SCREEN_Y                 | 52 | The y position of the top left corner of the drawn graphic |
| GPU_DRAW_COLOR           | 56 | The colour for drawing, if selected as colour source |
| GPU_DRAW_SHAPE           | 60 | UNUSED |
| GPU_DRAW_COLOR_SOURCE    | 64 | The source of the colours for the graphic. Can be either memory or the colour in GPU_DRAW_COLOR |
| GPU_COMMAND_DRAW         | 68 | If set, GPU will start drawing according to the values in the registers. GPU_IS_BUSY is set to high until it finished |
| GPU_IS_BUSY              | 72 | True, if GPU is busy. GPU will ignore draw calls while it is busy |
| GPU_VSYNC                | 76 | True, if vsync is currently high |
| GPU_HSYNC                | 80 | True, if hsync is currently high |
| GPU_COMMAND_SWAP_BUFFERS | 84 | If set, the two framebuffers will be swapped |

# Draw

# Colour Tables