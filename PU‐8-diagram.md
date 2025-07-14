## PU-8 PsNee modchip installation diagram
This was one of the earlier PlayStation 1 board designs that included RCA composite video output ports on the back. Most SCPH-1001’s here in the United States had this board inside.
Additionally many Japanese systems had this board including many SCPH-3000, SCPH-3500, and SCPH-5000’s.

![PU-8 a](https://github.com/kalymos/PsNee/blob/master/images/motherboard/pu-8a.png)

![PU-8 b](https://github.com/kalymos/PsNee/blob/master/images/motherboard/pu-8b.png)

Above are two installation diagrams for two different versions of the PU-8. The easiest way to know which you have is to look at the size of the Mechacon controller chip (next to SUBQ and SCLK/SQCK). If it’s large, use the bottom diagram, if it’s small, use the top diagram.

### About the points
For models SCPH-xxx1, SCPH-xxx2, all the points
are on the back, and you can ignore the RESET. On
the other hand, the model and SCPH_xxx0, you will
have to use the RESET point, and the BIOS points.

![BIOS 32p SCPH 1000-3000](https://github.com/kalymos/PsNee/blob/master/images/BIOS/32p%20SCPH%201000-3000-pic.png)

![BIOS 40p SCPH 1000-3000](https://github.com/kalymos/PsNee/blob/master/images/BIOS/40p%20SCPH%201000-3000-pic.png)

### Installation tips
Here are some tips I have for you when you are
soldering your chip into the PU-8.
* Cut your wires to be as short and direct as
possible.
* You don’t need to connect pins one and two of
the ATtinyX5 chip. Just desolder the wire.
* Use a multimeter to probe around for alternative
VCC and GND points closer to where you
position your chip for a cleaner installation.
* Try to position your chip towards the middle of
where all the wires need to go, to minimize wire
length.