# General
We reused the controller from the original SNES. wueHans has 2 SNES controllers connected. 

# Controller Protocol
See this webpage, how the SNES controller communicate with wueHans: https://gamefaqs.gamespot.com/snes/916396-super-nintendo/faqs/5395 

# Eletrical Integration
The SNES Controller operate on 5.0 V, whereas the ulx3s operates on 3.3 V. As such we built a voltage level shifter, so that the ulx3s and the SNES Controller can communicate with each other. The following schematic shows the level shifter for one SNES controller.
<img width="1920" alt="controllerConnection_schematic" src="https://github.com/user-attachments/assets/2902d6d3-80fd-4ec5-aa19-3de293cf15e2" />
