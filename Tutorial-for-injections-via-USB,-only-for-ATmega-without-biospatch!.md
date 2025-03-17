# Important Reminder: This method only works if your target for the modchip is an Arduino and you don't need the BIOS patch!
## List of equipment
* Two Arduino boards (e.g., Nano and Nano Pro)
* A soldering iron (the TS_100, found in most Chinese stores, is a good compromise)
* A little soldering wire
* And thin cable (awg26-30)

## Part 1:
### Install the Arduino IDE  
https://docs.arduino.cc/software/ide-v2/tutorials/getting-started/ide-v2-downloading-and-installing/

## Part 2:
### In the Arduino IDE, select the MCU build chai an Check that everything works properly by injecting the Blink sketch:  
* Connect your board
* File -> example -> 01. Basic -> blink  
* Tools -> Board -> Arduino AVR Board -> _your board_  
* Tools -> port -> _select your board’s port_   
* Tools -> Processore -> _your varient_  
* Tools -> programmer -> _Your card's programmer_  
* Sketch -> upload  

Arduino with blink sketches  
![Arduino with blink sketches](https://github.com/kalymos/PsNee/blob/master/images/tuto/blink-USB.gif)

For ATmega32U4 and ATtiny you can use this [diagram](https://github.com/kalymos/PsNee/wiki/PIN_LED), and modify the Blink sketch accordingly

* ATmega32U4 LED_BUILTIN -> PIN 10  
* ATtiny     LED_BUILTIN -> PIN 3  

## Part 3:  
### Open the sketch and configure the options. 
* Open the PSNee.ino sketch in the Arduino IDE.  

Choose your target console in the first section, "Select your console," by uncommenting the appropriate line:  
* //#define SCPH_xxxx -> #define SCPH_xxxx, for example.  
  
Then in the second section "Select your chip" choose the MUC which will become your modechip.  
* //#define ATmega328_168 -> #define ATmega328_168, for example. 

## Part 4:
### Compile and inject the program.  
* Sketch -> upload

Your PSNee should now be ready to install in your PlayStation.

## Part 6:
Follow the schematics available in the Wiki to install your PSNee in your console.  
You don't need to make the connections AX AY DX RESET.  

LED activities during boot without BIOS patch:  
![](https://github.com/kalymos/PsNee/blob/master/images/tuto/boot-no-BIOS.gif)