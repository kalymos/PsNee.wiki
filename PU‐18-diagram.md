## PU-18 PsNee modchip installation diagram
This board was used with a wide range of consoles from the SCPH-5000’s, and SCPH-5500’s, to even some SCPH-7000’s and SCPH-7500’s.

![PU-18](https://github.com/kalymos/PsNee/blob/master/images/motherboard/pu-18.png)

### About the points
For models SCPH-xxx1, SCPH-xxx2, all the points are on the back, and you can ignore the RESET. On the other hand, the model and SCPH_xxx0, you will have to use the RESET point, and the BIOS points. All of the points are fairly easy to solder to.

![BIOS 32pin SCPH 100_102_7000_9000](https://github.com/kalymos/PsNee/blob/master/images/BIOS/32p%20SCPH%207000-%3E100-pic.png)

![BIOS 32pin SCPH_3500_5000_5500](https://github.com/kalymos/PsNee/blob/master/images/BIOS/32p%20SCPH%203500-%3E5500-pic.png)

|PU-18 <br> motherboard revision number|
|      :------------------------:      |
|1-664-537-11                          |
|1-664-537-21                          |
|1-664-537-31                          |
|1-664-537-41                          |
|1-664-537-52                          |
|1-664-537-62                          |
|1-664-537-72                          |
|1-664-537-82                          |

### Installation tips
Here are some tips I have for you when you are
soldering your chip into the PU-18.
* Cut your wires to be as short and direct as possible.
* You don’t need to connect pins one and two of the ATtinyX5 chip. Just desolder the wire.
* A good place to put the chip is underneath where the legend is, towards the middle of everything.
* Use a multimeter to probe around for alternative VCC and GND points closer to
where you position your chip for a cleaner installation.