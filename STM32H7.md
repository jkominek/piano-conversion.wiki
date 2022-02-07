ST Microelectronics' STM32H7 series of microcontrollers is part of their high performance line, with significant processing power, RAM, flash, and a huge selection of peripherals.

https://www.st.com/en/microcontrollers-microprocessors/stm32h7-series.html

The goal is to squeeze everything in to the slightly cheaper STM32H742, which is pin compatible with a few of the higher-end parts in the line, particularly the STM32H743. That part is available on a Nucleo board, making it convenient for early-stage firmware development.

https://www.st.com/en/evaluation-tools/nucleo-h743zi.html

# Subtleties

## Bootloader

The errata for the STM32H74xx/75xx bootloader is a bit distressing. Turns out the USART bootloader can work on USART1 with the alternate pins, but you've got to sent the "wakeup" byte twice.

     To connect to the bootloader USART1 using PB14/PB15 pins, user must send two synchronization bytes.

More subtly:

     Jump issue on some application. Application stack pointer must be lower than (RAM end @ - 16 bytes) to guarantee it is working.

As near as I can tell, by "some application" they mean "all applications" and "to guarantee it is working" should be "to work". So how do you manage that? There's an example here: https://community.st.com/s/question/0D70X000007QVZm/detail?s1oid=00Db0000000YtG6&s1nid=0DB0X000000DYbd&emkind=chatterCommentNotification&emvtk=Ty7owy80XYoqSl21hfn_fwSGko8mOjSJIJsrxBnneoc%3D&s1uid=0050X000009yaBl&emtm=1579772880090&fromEmail=1&s1ext=0

And, as a note for myself, the relevant linker script is in STM32H743ZGTX_FLASH.ld at the root of the STM32CubeIDE project. The _estack value is set right at the top. Slapping the - 16 at the end of it makes everything work nicely.

## UART

While confirming that the ADC board UART could communicate over the RS485 link to an FT230XS, I found that the baud rate clock must've been running ~8% slow. Slower than the FT230XS could pick up on. I checked the registers (via the debugger) against the reference manual for the baud rate I expected, and found no discrepancy.

I switched from using the CSI oscillator (+/-1% accurate) to the HSI (+/-0.5% accurate), and also adjusted the PLL settings so that the multipliers and divisors were smaller. I'm not positive I understand the PLL specifications in the data sheet, but I'm guessing wildly that they might cause another +/-1% error. Possibly exacerbated by the huge multipliers I had configured. That seems to have fixed the problem, and now the FT230XS can interpret the output of the STM32H743's UART at the full 3Mbit/s.

## ADC

I have not fully fleshed this out, let alone confirmed it with the data sheet or ST, but, it appears you can't clock the ADC too slowly.

In 16 bit mode, running with ADC clocks from, maybe 10MHz to 40MHz (actual clock, after the double-secret extra clock/2 that happens on rev V silicon), the bottom 4 bits of my samples were usually zero. So if I plotted a histogram of a bunch of values that should be identical (constant input voltage) I'd get a gaussian spread across all the nearby samples which were divisible by 16. That can't possibly be an artifact of my analog stage. You can review the relevant schematics for rev2 of the ADC board in this repo; the ADCs are being fed by the direct output of an op amp. That's a nearly ideal input in the first place.

Skipping the investigate process, my theory is that the SAR ADC samples the input voltage into a cap over X ADC cycles. Then, conversions happen in a fixed 8.5 cycles, regardless of how much wall time that corresponds to. If the 8.5 cycles is too long, the charge in the sampling cap can dissipate, so the lower bits preferentially become 0.

The solution is to clock the ADC faster, and bump the sampling time up as necessary to ensure that the sampling cap can charge. Running the ADC at an actual 50 to 60MHz (keeping in mind the double-secret rev V clock/2 division), seems to get much better ADC results.

Triggering all 3 ADC conversions simultaneously also seems to be problematic. Setting one of the three (ADC 3) to trigger on the falling edge of the timer, instead of the rising edge, so it is converting when 1 & 2 aren't, also seems to improve the signal. (Dual interleaved mode, so that ADCs 1 and 2 aren't competing might also help, but proper configuration for that isn't immediately obvious.)

### ADC & DMA

Trying to do a DMA transfer after every ADC conversion (or, really a sequence of 7-8 conversions) was causing dropped... conversions, transfers, or interrupts. Couldn't quite tell which.

Increasing the DMA buffer size and doing a transfer every 4 conversions (sequence of) alleviated the dropped whatevers, and allowed the sampling rate to be increased from 15kHz to 16kHz.

# Noteworthy ST docs, and commentary

### [Reference Manual](https://www.st.com/resource/en/reference_manual/dm00314099-stm32h742-stm32h743753-and-stm32h750-value-line-advanced-armbased-32bit-mcus-stmicroelectronics.pdf)

Gonna need this to make it very far.

### [Getting started with STM32H74xI/G and STM32H75xI/G  hardware development](https://www.st.com/content/ccc/resource/technical/document/application_note/group0/e8/d8/d0/32/33/94/41/dd/DM00337873/files/DM00337873.pdf/jcr:content/translations/en.DM00337873.pdf)

Referenced for the basic circuit requirements.

### [Getting started with the STM32H7 Series MCU 16-bit ADC](https://www.st.com/resource/en/application_note/dm00628458-getting-started-with-the-stm32h7-series-mcu-16bit-adc-stmicroelectronics.pdf)

First thing to know is that X-bit ADCs don't give you X magically wonderful bits. They give you X bits, and some of the bottom ones are basically made up. From page 4 of the PDF we can see an Effective Number of Bits of 12.8 for single ended input. The figure is also based on using one of the direct ADC input channels, of which there are only two, and we're not bothering with using either. On the other hand, it assumes almost the shortest possible sampling period (1.5 ADC cycles, at 25 MHz. 50 MHz would, I believe, be the max).

There are 3 ADCs, and we'll put all three to use. 8 channels on one ADC, and 7 channels on each of the other two ADCs.

Our big problem is going to be Vref settling time. Basically, Vref has to settle to "accurate enough" before we can usefully take a measurement. Inductance of the package pins and external traces and such limits how quickly Vref can settle. This is why the board design as of 2020-11-02 has a dedicated voltage reference which can supply 20mA, the idea is to ensure Vref can be supplied with charge fast enough to ensure ideal operation. Might not make a difference.

Based on our use of a TQFP144 part, according to table 12 on page 14 of the PDF, our maximum ADC frequency when running all three ADCs is 7 MHz. Table 18 on page 17 says we can run the ADCs at a sample rate of 700ksps.  Slow ADC channels, which are most of ours, are limited to 1 Msps anyways, based on the data sheet.

Since we have 22 channels, and a maximum sample rate across them of 700ksps, we can max out at 31818 samples per second on each channel. Running at 480MHz, that would leave us 15085 cycles to process each set of samples. I'm not a low level ARM wizard, but that seems like plenty, with the samples coming in via DMA, and outgoing messages being sent via DMA as well. Really I expect 10 to 20 ksps would suffice, leaving between 24k and 48k cycles per set of measurements. We have minimal RAM requirements (a bit of calibration table perhaps?), so all of the critical data can be kept in the Time Critical Memory.

From the PCB design considerations:

* We are separating the analog and digital power planes. They also have separate linear regulators supplying them off the common 5V switching regulator.
* We haven't put caps on the ADC input pins. There are some space limitations. Instead each pin is fed by an op amp with extremely low input bias current, to ensure the input signals aren't disturbed, and that the ADC sampling caps are fed by a low impedance source.
* Input traces are about as short as we can make them while still squeezing decoupling caps in.
  * We could maybe flip the op amps and current conversion resistors, so that the final signal from the op amp doesn't have to pass a via?
* Voltage reference addressed above
* Decoupling capacitors; the advice here seems to be more stringent than that of other documents. I'm planning to place a 0.1uF on each power pin pair, and have another 4.7uF under the processor, on the side away from the supply regulator. I'm using 0805 parts with hand soldering sized pads, which makes more capacitors rather space consuming. Putting additional caps on every single power pin pair would necessitate dropping the oversized pads, at least. Possibly the use of 0604, which I'd rather avoid.

### [How to get the best ADC accuracy in STM32 microcontrollers](https://www.st.com/resource/en/application_note/cd00211314-how-to-get-the-best-adc-accuracy-in-stm32-microcontrollers-stmicroelectronics.pdf)

"This application note aim is to help understand ADC errors and explain how to enhance ADC accuracy."

### [Oscillator design guide for STM8AF/AL/S, STM32 MCUs and MPUs](https://www.st.com/resource/en/application_note/cd00221665-oscillator-design-guide-for-stm8afals-stm32-mcus-and-mpus-stmicroelectronics.pdf)

I pretty much hand-waved over the crystal and layout for it. I'm hoping the onboard 8MHz oscillator will suffice. If that's not the case, and a crystal has to be put on, hopefully I did the layout well enough that a crystal and caps can be selected that will work.

### [USB hardware and PCB guidelines using STM32 MCUs](https://www.st.com/resource/en/application_note/dm00296349-usb-hardware-and-pcb-guidelines-using-stm32-mcus-stmicroelectronics.pdf)

Important takeaways: The STM32H743 parts support crystal-less USB, and have the necessary pullup resistors on D+ built in. A voltage divider is necessary on the VBUS sensing pin. It references [this article](https://community.st.com/s/article/FAQ-Management-of-VBUS-sensing-for-USB-device-design) in the VBUS sensing docs, which don't appear to mesh well with the app note as regards current consumption.

### [STM32 microcontroller system memory boot mode](https://www.st.com/resource/en/application_note/cd00167594-stm32-microcontroller-system-memory-boot-mode-stmicroelectronics.pdf)

General notes on bootloader behavior across the product line, with separate sections detailing every part in the product line. Memory addresses, startup times, etc.

### [USART protocol used in the STM32 bootloader](https://www.st.com/content/ccc/resource/technical/document/application_note/51/5f/03/1e/bd/9b/45/be/CD00264342.pdf/files/CD00264342.pdf/jcr:content/translations/en.CD00264342.pdf)

Covers the serial bootloader protocol. It should be possible to program/reprogram/upgrade boards already installed and enclosed in a piano, by first programming the main board via USB (using STProg), and then using the main board to reprogram all of the ADC boards over their RS485/UART links. It might even be worth leaving production ADC boards permanently in bootloader mode, and letting the main boards confirm their firmware version, and then command them to boot.

### [Migration from RevY to RevV for STM32H743/753 and STM32H750 Value line microcontrollers](https://www.st.com/resource/en/application_note/dm00609692-migration-from-revy-to-revv-for-stm32h743753-and-stm32h750-value-line-microcontrollers-stmicroelectronics.pdf)

The double secret rev V errata.

### [EMC design guide for STM8, STM32 and Legacy MCUs](https://www.st.com/resource/en/application_note/an1709-emc-design-guide-for-stm8-stm32-and-legacy-mcus-stmicroelectronics.pdf)

Notes on microcontroller configuration, firmware design, and PCB layout for managing EMC.