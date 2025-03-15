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
### Select the MCU Build Chain in Arduino IDE
* Tools -> Board -> Arduino AVR Board -> _your board_  
* Tools -> Processore -> _your varient_

## Part 3:
### Check that everything works properly by injecting the Blink sketch 
* File -> example -> 01. Basic -> blink  
* Connect your board
* Tools -> port -> _select your board’s port _ 
* Tools -> programmer -> Your card's programmer
* Sketch -> upload  

For ATmega32U4 you can use this [diagram](https://github.com/kalymos/PsNee/wiki/PIN_LED), and modify the Blink sketch accordingly

* LED_BUILTIN -> PIN 10

## Part 4:  
### Open the sketch and configure the options. 
* Open the PSNee sketch in the Arduino IDE.
* select the PSNee.ino file.
* Choose your target console in the first section, "Select your console," by uncommenting the appropriate line:  
* //#define SCPH_xxxx -> #define SCPH_xxxx, for example.
  
Then in the second section "Select your chip" choose the MUC which will become your modechip.  
* //#define ATmega328_168 -> #define ATmega328_168, for example. 

## Part 5:
### Compile and inject the program.  
* Sketch -> upload

Your PSNee should now be ready to install in your PlayStation.

## Part 6:
Follow the schematics available in the Wiki to install your PSNee in your console.  
You don't need to make the connections AX AY DX RESET.