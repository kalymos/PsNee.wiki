## PU-20 PsNee modchip installation diagram
This board was used exclusively with the SCPH-7000 series of consoles.

![PU-20](https://github.com/kalymos/PsNee/blob/master/images/motherboard/pu-20.png)

### About the points
For models SCPH-xxx1, SCPH-xxx2, you can ignore the RESET. On the other hand, the model and SCPH_xxx0, you will have to use the RESET point, and the BIOS points.All of the points are fairly easy to solder.

![BIOS 32pin SCPH 100_102_7000_9000.png](https://github.com/kalymos/PsNee/blob/master/images/BIOS/32pin_SCPH_100_102_7000_9000.png)

|PU-18 <br> motherboard revision number|
|      :------------------------:      |
|1-668-413-12                          |
|1-668-413-22                          |
|1-668-413-32                          |
|1-668-413-42                          |
|1-668-413-52                          |

### Installation tips
Here are some tips I have for you when you are soldering your chip into the PU-20.
* Cut your wires to be as short and direct as possible.
* You don’t need to connect pins one and two of the ATtinyX5 chip. Just desolder the wire.
* The DATA pin can be trickier to solder, make sure you don’t use too much solder or you risk bridging pins on the chip.