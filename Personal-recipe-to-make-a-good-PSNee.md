# This method allows you to cover all the possibilities offered by PSNee
## List of equipment
* Arduino cards (for example a nano or uno) to become the ISP gateway
* Your target to make your modchip (e.g. a nano pro, ATtiny)
* A soldering iron (the tTS_100 found in all Chinese stores is a good compromise)
* A little soldering wire
* And thin cable (awg26-30)
* [BIOS dumper](Just-what-you-need-to-know-to-know-your-BIOS-with-BIOS-Dumper-2.6.) if you want to install it on a old Japanese

## Part 1:
### Install the Arduino IDE  
https://docs.arduino.cc/software/ide-v2/tutorials/getting-started/ide-v2-downloading-and-installing/

## Part 2:
### Take care of the Arduino board to transform it into an ISP gateway
In Arduino IDE select MUC buildchain for the ISP gateway   
* Tools -> Board -> Arduino AVR Board -> your board  
* Tools -> Processore -> your varient  

Check that everything works well by injecting for example the blink sketch from the IDE  
* File -> example -> 01. Basic -> blink   
* Connect your card that you want to turn into an ISP gateway to USB
* Tools -> port -> the port of your card  
* Sketch -> upload

Convert an Arduino into an ISP Gateway
* File -> example -> 11. ArduinoISP -> ArduinoISP
* Sketch -> upload  

https://docs.arduino.cc/built-in-examples/arduino-isp/ArduinoISP/  

## Part 3:
### Install the PSNeecore file in the arduino/hardware/ directory, if it does not exist create it.  

## Part 4:
### Connect your Arduino board or the MCU you want to use as a modchip to your ISP gateway, according to the [schematics](https://github.com/kalymos/PsNee/wiki/ISP-gateway).   
Redo the blink test by changing the settings to check if the ISP gateway is ok.   
* File -> example -> 01. Basic -> blink   
* Tools -> Board -> PSNeeCore -> your MCU for the modchip  
* Tools -> Varient -> your MCU varient for the modchip     
* Tools -> port -> the port of ISP gateway
* Tools -> programmer -> Arduino as ISP
* Sketch -> upload using a programmer  

For ATtiny you can use this [diagram](/PsNee/wiki/PIN_LED), and modify the blink sketch accordingly LED_BUILTIN -> PIN 3

## Part 5:  
### Selecting options in the sketch.  
Open the PSNee sketch on Arduino, select the PSNee.ino file, and choose your target console in the first section, "Select your console," by uncommenting the appropriate line.  
* //#define SCPH_xxxx -> #define SCPH_xxxx, for example.
  
Then in the second section "Select your chip" choose the MUC which will become your modechip.  
* //#define ATmega328_168 -> #define ATmega328_168, for example. 

To find out your BIOS version, use [BIOS dumper](Just-what-you-need-to-know-to-know-your-BIOS-with-BIOS-Dumper-2.6.).

## Part 6:
### Compile and inject the program.  
* Sketch -> upload using a programmer  

Normally your PSNee is ready to be installed in your dear console.

## Part 8:
### Install your PSNee in your console according to the schematics available in this Wiki.   
If your console does not require a bios patch, ignore the AX AY DX RESET pins.  
If your console requires a bios patch, for the AX AY DX pins follow the BIOS Pin diagram.  
**AY pin is only needed on machines with bios V1.0j V1.1j**  

Now you can enjoy your delicious pancakes hot off the burner on your PS1;P