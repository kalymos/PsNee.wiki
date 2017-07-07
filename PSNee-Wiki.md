# # # # # PsNee is a project built around the Arduino, for the removal of the protection of the PlayStation 1, in order to play the backup of you games.
# 
-----------------------------------------------------------

There are 3 branches in the project they have all their usefulness.

--------------------------------------------------------------------------

The master is the branch (historical) there are two versions, which have different compatibliter.

The branch postal2201 is optimized for attiny 13A.

These two branch is the same wiring to MultiMode. 

The most complete source I've found for photos of wiring
http://darius-saturn.com/forum/viewtopic.php?f=174&p=153908#p153905.

The conversion, MultiMode pin = PsNee pin.

        MultiMode V3                  PsNee v6                   PlayStation
    chip pin     name            Arduino pin      name      ps pin         name

    pin-1  = 3.5v              Arduino pin-vin = 3.5v     3.5v         = supply
    pin-2  = stealth signal                               IC304.Pin-44 = XLT
    pin-3  =                   Arduino pin 12  = biosD2   IC102.Pin-15 = D2
    pin-4  = reset line        Arduino pin 11  = biosA18  Ic102.Pin-31 = A18
    pin-5  = « Gate »          Arduino pin-9   = gate     IC732.Pin-5  = WFCK
    pin-6  = data output       Arduino pin-8   = data     IC732.Pin-42 = CE0
    pin-7  = dooor signal      Arduino pin-10  = lid      IC304.Pin-19 = DOOR
    pin-8  = gnd               Arduino Pin-Gnd = gnd      GND          = gnd
        

------------------------------------------------------------------------------

The branch psxdev.net is notably diferante, the wiring changes for a great part.

For now some photos are available on 
http://www.psxdev.net/forum/viewtopic.php?f=47&t=1262


        MultiMode V3                 PSNee ramen3                PlayStation
     chip pin     name         Arduino pin      name          ps pin         Name
 
    pin-1  = 3.5v              Arduino pin-vin = 3.5v         3.5v         = supply

    pin-5  = « Gate »          Arduino pin-9   = gate_wfck 9  IC732.Pin-5  = WFCK           
    pin-6  = data output       Arduino pin-8   = data 8       IC732.Pin-42 = CEO
                               Arduino pin-7   = subq 7       IC304.Pin-24 = SUBQ
                               Arduino pin-6   = sqck 6       IC304.Pin-26 = SQCK
    pin-8  = gnd               Arduino Pin-Gnd = gnd          GND          = gnd
