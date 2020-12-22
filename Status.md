key:

* → currently in progress
* ✓ finished

I'm starting to subsume this into actual Github issues, as they're more reference-able and can have more detailed comments added more easily. See https://github.com/jkominek/piano-conversion/issues

The list of what needs to be done looks like:

1. ✓ Finish rough draft of the ADC board design.
1. ✗ Write firmware against the STM32H743 Nucleo board to confirm that
   the desired features can cooperate with enough CPU power to spare.
    * Didn't get to this before the real board seems to be working. No sense writing against the Nucleo board now.
1. ✓ Design the trivial sensor PCB.
1. ✓ Design an initial version of the LED power board.
1. ✓ Design a USB-to-RS485 board suitable for allowing a PC to act as ADC or main board. ("link adapter")
1. ✓ Have a batch of all of those fabricated.
1. ✓ Design main board.
1. ✓ Receive boards
1. ✓ Bring up link adapter board
1. ✓ Bring up LED power board
    * See revision notes.
1. → Progressively bring up the ADC board. (See [[Board Revision Notes]])
    1. ✓ power stages
    1. ✓ sensing & analog amplification
        * ordered wrong footprint of op amps
    1. ✓ RS485 transceiver
    1. ✓ microcontroller
1. Anything in there could require a board respin if the problem is bad
   enough to prevent the first boards from being hacked into a working state.
1. → Write firmware for ADC board.
1. Write & test initial firmware for the main board
1. ✓ Order main boards
1. ✓ Finish any ADC board work.
1. ✓ Revise LED power boards for more features.
1. Design any other smaller boards necessary for a finished product
   (test equipment for sensor boards, pedal sensor boards, damper motor
   control).
    * ✓ TTL to MIDI DIN board
    * ✓ Pedal ADC board
1. Receive main boards, perform bring up
    1. Power
    1. SPI UART
    1. I2C
    1. RS485 transceivers
    1. USB
    1. Ethernet?
    1. Control of minor peripherals?
1. Integrate main board and ADC boards
