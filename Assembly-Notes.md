# Current state of these notes

These cover something between whatever the latest release is, and the current HEAD of development.

They're intended for people interested in hand assembling boards for purposes of working on the hardware or software, not for "end users".

# Tools/skills necessary

* Ability to solder 0.5mm pitch leaded parts.
* Soldering iron and solder appropriate for the task.
* Solder flux. Please. Please use solder flux.
* Some fine point tweezers.
* ST/Link for programming the boards via the JTAG header. The ST/Link-V2 is 497-10484-ND on DigiKey. There are slightly cheaper comparable products on Amazon which will require fiddling with a number of loose wires.

### Suggested tools

* Hot air rework station for fixing mistakes.
* Optical magnification so you can check your work.
* Digital multimeter with fine tipped probes, for checking your work.

# System level assembly notes / parts

### Power

You need sources of +5V, +15V and +48V, all DC. Some slight adjustability in each of those will help with electrical efficiency. You probably can't find a module that does all of them. I suggest buying 3 DIN rail modules and putting them on a cheap segment of DIN rail.

* +5V
  * Meanwell HDR-60-5
  * If you use switching regulators on ALL of your boards (VR05S3V3 suggested), then turning this supply UP to its maximum voltage will increase efficiency.
  * If you use any linear regulators, you should try and run as low as possible. That will depend on the firmware.
* +15V
  * Meanwell HDR-30-15
  * Turning it down to its minimum is probably best.
* +48V
  * Meanwell HDR-30-48
  * Turning it down at least slightly will reduce heat on the LED power board significantly. Aim for 44V to 45V. You might be able to turn it all the way down.

### Cabling

* The main power supplies connect to the relevant boards via screw terminals on either end. I'd suggest ~20awg stranded wire for those connections.
* The main board connects to the ADC boards with off-the-shelf ethernet cable. I'd suggest premade patch cables no longer than necessary, and chosen to ease cable management.
* Each sensor board will have 1 two-wire connection to its corresponding ADC board. The LED portion of the sensor boards will be chained together in groups of 22. The cathode of one board should go to the anode of the next. Female-ended Dupont connector jumper wires are suggested. At the start and end of each string of 22,  you'll need to connect the first anode to the POSITIVE pin of an LED string connector on the LED power board. The NEGATIVE pin of that string will be connected to the final cathode of the string. Cut a female dupont jumper in half, and solder on a bunch of extra wire to reach from where the string is mounted to the LED power board. Cover the joint in heat shrink tubing.
  * https://www.amazon.com/dp/B077N58HFK/

# Notes by board

### LED Power

* Power connections: I use screw terminals. Whatever sort of terminal block, or pin headers you like can be used.
* The 8 TO-220 MOSFETs do not all have to be installed if you don't need to support 176 sensors.
* The MOSFETs are the major heat source on the board. The heat they generate is going to be very constant, so extra thermal mass in the heatsink is of no value. Aluminum foil would probably be ideal if it was strong enough not to fall apart. I suggest very thin aluminum or copper sheet.
* The 8 through hole current setting resistors in the middle should be mounted vertically, with the body of the resistor towards the middle of the board, and the loop of wire nearer to the FETs. That should minimize heat transfer along the PCB trace into the resistor. (Yes, that will be minimal, but the resistor orientation is free.)
* Remember to set an I2C address either by soldering on some 0805 resistors for a semi-permanent selection, or putting on headers and using shunts. (If you use, say, ~10k ohm resistors, then you can still change it later with the headers and shunts.)
* You can omit one of the Qwiic/easyC JST connectors if you don't want to do pass through. But the I2C comms to this board are very limited, so it's a good thing to involve in a chain.
* There's a spot for a Really Big through hole cap. You probably don't need it!
  * If your +48V power cable is very very long, maybe it would be useful?
  * It's on the +48V rail, so you should choose something with a higher voltage rating than whatever the max of your +48V supply is. That probably means a >=60V cap, **not** a 50V cap!