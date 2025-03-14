## MCU currently supported.
    • ATmega328/168 (Arduino Uno/Mini/Mini Pro)
    • ATmega32u4 (Arduino Leonardo/Micro/Micro Pro)
    • ATtiny25/45/85 (Not compatible with the biospatch)

## The oversimplified way to do it
    • Choosing your compilation options.
    • Compilation.
    • Configure fuses. 
        ◦ ATmega, H: DF, L: EE, E: FD
        ◦ ATtiny, H: DF, L: E2, E: FD
    • Injecting the code into the target.
    • Soldering the modchip according to the diagrams.

## Find out if my console needs a biopatch
- When a biopatch is needed: All Japanese consoles, and the European SCPH-102 console (PS One)   
- Those that don't need the biospatch: All American, all fat European, "and all SCPH-xxx3"  

# [Personal recipe to make a good PSNee via ISP (complete tutorial for all possibilities)](Personal-recipe-to-make-a-good-PSNee)
[Tutorial for injections via USB, only for Arduino without biospatch!](https://github.com/kalymos/PsNee/wiki/Tutorial-for-injections-via-USB,-only-for-ATmega-without-biospatch!)

## Pinout MCU & Arduino
- [Pinout ATtiny25_45_85](Pinout-ATtiny25_45_85)
- [Pinout Arduino Nano](Pinout--Arduino-Nano)
- [Pinout Arduino Micro](Pinout-Arduino-Micro)
- [Pinout Arduino Pro Micro](Pinout-Arduino-Pro-Micro)
- [Pinout Arduino Pro Mini](Pinout-Arduino-Pro-Mini)

## Motherboard diagram
- [PU‐7 diagram](PU‐7-diagram)
- [PU‐8 diagram](PU‐8-diagram)
- [PU‐16 diagram](PU‐16-diagram)
- [PU‐18 diagram](PU‐18-diagram)
- [PU‐20 diagram](PU‐20-diagram)
- [PU‐22 diagram](PU‐22-diagram)
- [PU‐23 diagram](PU‐23-diagram)
- [PM‐41 diagram](PM‐41-diagram)
- [PM‐41 (2) diagram](PM‐41-(2)-diagram)

## BIOS diagram
To know your BIOS version, essential for old Japanese, the [BIOS dumper](Just-what-you-need-to-know-to-know-your-BIOS-with-BIOS-Dumper-2.6.) project works very well.
- [BIOS V1.0j V1.1j 40PIN](BIOS-V1.0j-V1.1j-40PIN)
- [BIOS V1.0j V1.1j 32PIN](BIOS-V1.0j-V1.1j-32PIN)
- [BIOS V2.2j 40PIN](BIOS-v2.2j-40PIN)
- [BIOS V2.2j V3.0j 32PIN](BIOS-v2.2j-v3.0j-32PIN)
- [BIOS V4.0j -> 4.5e 32PIN](BIOS-v4.0j-‐---v4.5e-32PIN)

## Other diagrams  
- [PIN_LED](https://github.com/kalymos/PsNee/wiki/PIN_LED)  
- [PIN_SWITCH](https://github.com/kalymos/PsNee/wiki/PIN_SWITCH)  
- [ISP gateway](https://github.com/kalymos/PsNee/wiki/ISP-gateway)

## PsNee modchip drawbacks
Due to the extensive coverage of different PS1 models, there is no universal compilation.

## PsNee modchip advantages
The greatest strength of the PsNee modchip is the fact that it’s much more modern than PIC based modchips, and covers all PS1 models. Using AVR chips means that programming a PsNee chip is much easier, and many people may already have something like an Arduino which can be used as a PsNee modchip.  
Using more powerful processors allows the modchip to work with American, European, and Japanese PlayStation 1’s with a single chip. It can even patch the BIOS Note that this BIOS patch dont works with ATtiny chips.

## PsNee modchip source code
It supports the following microcontrollers:These chips fall into two categories, ATmega based chips, and ATtiny based chips. ATmega chips cost more, but allow for BIOS patching. ATtiny chips cost less. ATmega chips are also considerably larger in size, making them more difficult to fit into a system when compared to the ATtiny chips.

## PAL and NTSC incompatibility with your TV
In North America we have NTSC-U/C consoles and TV’s, and in Japan there are NTSC-J consoles and TV’s. Meanwhile Europe and some other parts of the world there are PAL consoles and TV’s. In the case of the PlayStation 1 the modchip can be used to unlock the console’s ability to output video for any region based on the game being played.  
The problem with this is that not all TV’s accept all input signals. For example if you put a PAL game into your modded system and try to play it on an American TV you might not get any video on your TV.

To get around this problem I recommend buying a cheap composite to HDMI converter. Typically these will take the weird analog signal that may be associated with a game from another region, and convert it into a nice and standard HDMI signal that your TV will display without any problems.

## Japanese consoles and video glitch with PAL games
Japanese consoles with specific clocks will produce bad video signal there are mods to replace the crystal with a pulse generator https://github.com/L10N37/PSXTAL for more information.  
## Things just for curiosity  
- [List of motherboards by console version number](List-of-motherboards-by-console-version-number)
- [PlayStation 1 modchip history](PlayStation-1-modchip-history)