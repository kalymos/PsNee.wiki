## List of ingredients
* Two Arduino cards (for example a nano, and a Nano Pro).
* A soldering iron (the tTS_100 found in all Chinese stores is a good compromise)
* A little soldering wire
* And thin cable (awg26-30)
* [BIOS dumper](Just-what-you-need-to-know-to-know-your-BIOS-with-BIOS-Dumper-2.6.) if you want to install it on a old Japanese

## Part 1:
Install the Arduino IDE  
https://docs.arduino.cc/software/ide-v2/tutorials/getting-started/ide-v2-downloading-and-installing/

## Part 2:
Check that everything works well by injecting for example the blink sketch from the IDE  
* File -> example -> 01. Basic -> blink  
1. If you don't need the bios patch you can simply program via USB (COM), skip to step 5 (personally I stopped using this method) 
2. If you need a bios patch, or if you use ATtiny, you must use the full method  

* Tools -> card -> arduino AVR board -> your board intended to become the ISP gateway  
* Tools -> port -> the port of your card  
* Tools -> programmer -> arduinoISP  

If as heard your card flashes you can go to the next step  

## Part 3:
Use an arduino to turn it into an ISP gateway  
https://docs.arduino.cc/built-in-examples/arduino-isp/ArduinoISP/  
Connect your chip that you want to use as PSNee, redo the test with the blink sketch by changing the program.  
* Tools -> programmer -> arduino as ISP  

If you succeeded, the serious stuff begins.  

## Part 4:
Install the PSNeecore file in the arduino/hardware/ directory, if it does not exist create it.  

## Part 5:  
### Selecting options in the sketch.  
Open the PSNee sketch on Arduino, select the PSNee.ino file, and choose your target console in the first section, "Select your console," by uncommenting the appropriate line.  
* //#define SCPH_xxxx -> #define SCPH_xxxx, for example.
  
Then in the second section "Select your chip" choose the MUC which will become your modechip.  
* //#define ATmega328_168 -> #define ATmega328_168, for example. 

To find out your BIOS version, use [BIOS dumper](Just-what-you-need-to-know-to-know-your-BIOS-with-BIOS-Dumper-2.6.).

## Part 6:
In Arduino IDE select MUC buildchain  
1. via USB  
* Tools -> Board -> Arduino AVR Board -> your board  
* Tools -> Processore -> your varient
2. via ISP  
* Tools -> Board -> PSNeeCore -> your MUC  
* Tools -> Varient -> your varient  

## Part 7:
Compile and inject the program.  
* Sketch -> verify/compile  

1. For USB injection  
* Sketch -> upload

2. For ISP injection  
* Sketch -> upload using a programmer  

Normally your PSNee is ready to be installed in your dear console.

## Part 8:
Install your PSNee in your console according to the schematics available in this Wiki.   
If your console does not require a bios patch, ignore the AX AY DX RESET pins.  
If your console requires a bios patch, for the AX AY DX pins follow the BIOS Pin diagram.  
**AY pin is only needed on machines with bios V1.0j V1.1j**  

Now you can enjoy your delicious pancakes hot off the burner on your PS1;P