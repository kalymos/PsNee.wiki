Fuse problems can sometimes be complicated to diagnose, and also tedious to program and explain how to do it for Arduino IDE.  
To avoid all these problems, I created PSNeecore, which is simply a board management library, with the unique feature of automatically configuring fuses correctly. Regardless of the choice you made.
As mentioned in the tutorials, you can simply install it in your arduino/hardware/ directory, if it does not exist create it on.  

* Windows: C:\Users{username}\Documents\Arduino
* macOS: /Users/{username}/Documents/Arduino
* Linux: /home/{username}/Arduino

Normally if you don't use a bios patch, or ATtiny the default fuse configuration doesn't really have a problem, on the other hand if you use the bios patches, or an ATtiny, it is necessary to have specific programming.  

For the record, I am giving you here the correct fuse configurations.  
* ATmega, H: DF, L: EE, E: FD  
* ATtiny, H: DF, L: E2, E: FD  

If you want to learn more about fuses, go see the [Fuse Calculator](https://www.engbedded.com/fusecalc/)