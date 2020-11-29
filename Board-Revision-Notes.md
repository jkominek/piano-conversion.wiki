# ADC Board

## Rev0

* Misunderstood JTAG header and omitted the VTRef.
  * Workaround is an air wire.
  * Connected +3.3V to JTAG pins 1 & 2 in commit 27f18846

# LED Power Board

## Rev0

* Meant to put on some sort of control lines which could turn off the LEDs, for automatic calibration purposes. Maybe an I2C IO expander? With Qwiic header?
* Meant to switch the MOSFET footprint to TO-220, to use more common FETs.

# Link Adapter

## Rev0

* Ground pins of "To ADC" port are isolated from the ground plane.
  * Workaround is an air wire.
