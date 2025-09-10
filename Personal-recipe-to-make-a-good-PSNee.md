# This method allows you to cover all the possibilities offered by PSNee
## List of equipment
* Arduino board (e.g., Nano or Uno) to act as the ISP programmer
* Your target device to become the modchip (e.g., Nano Pro, ATtiny)
* A soldering iron (the TS_100, found in most Chinese stores, is a good compromise)
* A little soldering wire
* And thin cable (awg26-30)
* [BIOS dumper](Just-what-you-need-to-know-to-know-your-BIOS-with-BIOS-Dumper-2.6.) if you want to install it on an old Japanese console

## Part 1:
### Install the Arduino IDE  
https://docs.arduino.cc/software/ide-v2/tutorials/getting-started/ide-v2-downloading-and-installing/

## Part 2:
### In the Arduino IDE, select the MCU build chai for you ISP programmer, an check that everything works properly by injecting the Blink sketch:  
* Connect your board
* File -> example -> 01. Basic -> blink  
* Tools -> Board -> Arduino AVR Board -> _your board (programmer)_  
* Tools -> port -> _select your board’s port (programmer)_   
* Tools -> Processore -> _your varient (programmer)_  
* Tools -> programmer -> _Your card's programmer_  
* Sketch -> upload  

![](https://github.com/kalymos/PsNee/blob/master/images/tuto/blink-USB.gif)  

For ATmega32U4 you can use this [diagram](https://github.com/kalymos/PsNee/wiki/PIN_LED), and modify the Blink sketch accordingly (Unlike normal Arduinos, these platforms do not have LED_BUILTIN and you have to add one) 

* ATmega32U4 LED_BUILTIN -> PIN 10  

## Part 3:
### Convert an Arduino into an ISP programmer
* File -> example -> 11.ArduinoISP -> ArduinoISP
* Sketch -> upload  

https://docs.arduino.cc/built-in-examples/arduino-isp/ArduinoISP/  

## Part 4:
### Install the PSNeecore
* Install the PSNeecore directory in the arduino/hardware/ directory, If the hardware directory does not exist, it must be created.
- Windows: C:\Users\{username}\Documents\Arduino\hardware  
- macOS: /Users/{username}/Documents/Arduino/hardware  
- Linux: /home/{username}/Arduino/hardware  
* reboot arduino


## Part 4:
### Connect your Arduino board or the MCU you want to use as a modchip, to your ISP programmer that you just created, following the schematics.  
 
I introduced this test because even if avrdude tells you that it correctly injected the code, in reality it only knows that it was able to transmit it to the ISP programmer, and to know if there is no problem in the connections between the programmer and the target, the only way is to see a program running on the target.  

![Arduino_ISP_wires](https://github.com/kalymos/PsNee/blob/master/images/schemat/Arduino_ISP_wires.jpg)  
Check if your iSP programmer can correctly inject the code into your target, by running the Blink test again   
* File -> example -> 01. Basic -> blink   
* Tools -> Board -> PSNeeCore -> _your MCU for the modchip (target)_  
* Tools -> Processor -> _your MCU varient for the modchip (target)_     
* Tools -> port -> the port of _ISP programmer_
* Tools -> programmer -> Arduino as ISP
* Sketch -> upload using a programmer  

Normally your target should flash  
![blink-ISP](https://github.com/kalymos/PsNee/blob/master/images/tuto/blink-ISP.gif)  
For ATtiny, and ATmega32U4 you can use this [diagram](https://github.com/kalymos/PsNee/wiki/PIN_LED), and modify the Blink sketch accordingly (Unlike normal Arduinos, these platforms do not have LED_BUILTIN and you have to add one) 
- ATtiny LED_BUILTIN -> PIN 3
- ATmega32U4 LED_BUILTIN -> PIN 10

## Part 5:  
### Selecting options in the sketch.  
- Open the PSNee sketch on Arduino.
- select the PSNee.ino file.
Choose your target console in the first section, "Select your console," by uncommenting the appropriate line.  
* //#define SCPH_102 -> #define SCPH_102, for example.
  
In the second section, "Select your chip," choose the MCU that will become your modchip:
* //#define ATmega328_168 -> #define ATmega328_168, for example. 

To determine your BIOS version, use the [BIOS dumper](Just-what-you-need-to-know-to-know-your-BIOS-with-BIOS-Dumper-2.6.).

## Part 6:
### Compile and inject the program.  
* Sketch -> upload using a programmer  

Your PSNee should now be ready to install in your PlayStation.

## Part 7:
### Install your PSNee in your console following the schematics available in the Wiki.   
If your console does not require a BIOS patch, ignore the AX, AY, DX, and RESET pins.  
If If your console requires a BIOS patch, follow the BIOS pin diagram for the AX, AY, and DX pins.  
**AY pin is only needed on machines with BIOS V1.0j or V1.1j.**  

LED activities during boot with BIOS patch:  
![boot-BIOS](https://github.com/kalymos/PsNee/blob/master/images/tuto/boot-BIOS.gif)  
Now you can enjoy your delicious pancakes hot off the burner on your PS1;P