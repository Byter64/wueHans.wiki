# General
The graphic is a 2D accelerator. It was designed with sprite based graphics in mind. It supports screens with a format of 480x800 with 60 fps and 24-Bit colors and internally renders everything at 240x400 at 60 fps and 16-Bit colors.

The graphic system consists of 2 framebuffers, 1 GPU, 1 HDMI_Out and 1 buffer controller. The buffer controller is responsible for switching the two buffers. The buffer swapping can happen immediatley or synced to the V-Synchronisation signal. One of the two framebuffers is sent to the screen ("back" framebuffer) while the other one is always written to by the GPU ("front" framebuffer). The GPU offers two commands:
1. DRAW: draws an excerpt of an image from memory 
2. CLEAR: clears the whole screen with one color

# Interface

| Name | Type | Description |
| :-   | :-:      | :-           |
| clk25Mhz                 | in | A 25 MHz clock. A 37 MHz clock (pixelclock) and a 185 MHz will be derived by a pll from this for the video output |
| cpuClk                   | in | The clock for the buffer controller. This should be the same as the clock from which the graphic system is controlled, normally a cpu. |
| reset                    | in | The reset signal. 1 == reset |
| gpdiDp[3:0]              | out| The gpdi output from the HDMI_Out module. This should be directly connected to the gpdi positive ports of the Ulx3s |
| hdmi_pixClk              | out| The pixelclock of the HDMI_Out. As of now, this is also the clock at which the GPU is runnig |
| hdmi_vSync               | out| The V-Sync signal of the HDMI_Out |
| swapBuffers              | in | A rise on this input tells the buffer controller to swap the buffers |
| isVSynced                | in | If high, the buffers will be swapped after the next V-Sync, else they will be immediatley swapped |
| gpu_MemData[15:0]        | in | The image data (pixel color) read from the memory |
| gpu_MemValid             | in | If high, the data at gpu_MemData is valid and the GPU will continue |
| gpu_MemAddr[31:0]        | out| The memory address at which the GPU wants to read image data |
| gpu_MemRead              | out| If rising, a read is requested at gpu_MemAddr. The GPU will wait until gpu_MemValid is high |
| gpu_CtrlAddress[31:0]    | in | The start of the image in memory |
| gpu_CtrlAddressX[15:0]   | in | The x offset within the image |
| gpu_CtrlAddressY[15:0]   | in | The y offest within the image |
| gpu_CtrlImageWidth[15:0] | in | The width of the image |
| gpu_CtrlWidth[10:0]      | in | The width of the excerpt to be drawn |
| gpu_CtrlHeight[9:0]      | in | The height of the excerpt to be drawn |
| gpu_CtrlX[10:0]          | in | The x position on the screen where the excerpt will be drawn. (0\|0) is top-left  |
| gpu_CtrlY[9:0]           | in | The y position on the screen where the excerpt will be drawn. (0\|0) is top-left |
| gpu_CtrlDraw             | in | On rising edge, the GPU will start drawing the given excerpt of the given image onto the given screen position |
| gpu_CtrlClearColor[15:0] | in | The color for a clear operation |
| gpu_CtrlClear            | in | On rising edge, the GPU will start setting the whole screen to the given color |
| gpu_CtrlBusy             | out| If high, the GPU is currently busy with drawing pixels and therefore not open to any new commands. Incoming commands during high will be ignored |

# Usage on the Ulx3s
The clock and the GPDI_P ports can be directly connected to these pins on the FPGA. The graphic system will automatically instantiate a PLL to generate the pixel (37 MHz) and video transfer clock (185 MHz). The pixel clock is given as an output in case other modules need to be added into the same clock domain as the graphic system. The cpu clock is only connected to the buffer controller, which handles swapping the frame buffers. The buffer controller should use the same clock as the module that is connected to isVsynced and swapBuffers so that no clock domains are crossed.

The gpu_Mem* ports come from the GPU and are its memory interface. The GPU only reads from outside memory and has no internal memory. Each pixel that needs to drawn through a DRAW command needs to be read through this memory interface.

The gpu_Ctrl* ports give data and commands to the GPU. If gpu_CtrlBusy == 1, the graphic system controller needs to wait for any further commands, because the GPU will otherwise ignore them. However, the data can already be prepared as the GPU internally saves all information for its current command. When gpu_CtrlClear is rising, a CLEAR command will be registered, when gpu_CtrlDraw is rising, a DRAW command will be registered.