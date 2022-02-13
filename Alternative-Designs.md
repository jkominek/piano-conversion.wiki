# Proposed by others.

Per the [FAQ](https://github.com/jkominek/piano-conversion/wiki/FAQ), "Why are you using ADCs?" is a common question. The most common suggestions are something like:

## Do exactly what CyberGene did; use a bunch of trimpots and comparators.

That's an option. Just powering the LEDs with constant current, and then hooking the comparators up to enough GPIO pins that we could trigger interrupts from all of them _would_ be an improvement over his design.

Since I want to have sensors on hammers and key sticks, and you need at least 2 comparators per sensor, that's 384 comparators. But that's not insurmountable.

## Do almost what CyberGene did, but replace the trimpots with DACs since you don't want to adjust things manually.

The problem here is that DACs are "less common" than ADCs. Given the parts that you can buy, today, from electronic component manufacturers, it is easier to get ADCs than DACs. The ADCs are denser, and cheaper per channel than DACs.

This isn't immediately obvious to the naive Internet commentor. The two things sound like inverses, they know just enough to know that DACs do actually exist, etc, etc. Obviously hundreds of DACs just shouldn't be a problem.

I'm not positive why DACs are less common, but my expectation is that microcontrollers and electronics in general are used to take in sense information from a bunch of sources, and then synthesize it to control 1 thing. Hence, lots of sensors coming in via ADCs, and just a handful of control signals going back out via DACs. The motor control case is a common one. You put a single microcontroller on a motor to operate it, and it measures many channels of back EMF, plus input voltages, currents, temperatures, encoder outputs, vibration, etc. And the outputs will just be _when_ to connect/disconnect motor phases from the bus power.

## Lots of Teensy boards.

### A la CyberGene

That was basically the original project. So, you could do that.

### For ADC purposes

**TODO** clean this up a bit more

Teensies are relatively quite expensive. I don't remember my calculations from trying to work out such a design, but I believe the one design being worked on requires 11 Teensies, and still needs a bunch of external, relatively expensive, ADCs soldered onto a carrier board for the corresponding Teensy. That's about $300 in Teensies, compared to about $152 in microcontrollers for my system. The board-on-board soldering necessary to get high-speed interconnect between the Teensy and external ADCs is not a service offered by discount assembly houses. So any implementation is going to require standard price assembly houses (not cheap), if they'll even take the job. 

# Other designs

## FPGAs

Ok, we've established that DACs and comparators are a route, but DACs aren't common. But, we can actually make DACs, if we pipe a high frequency square wave through a low-pass filter, the output will be a voltage proportional to the duty cycle of the square wave. Where can we get high frequency square waves with varying duty cycle?

FPGAs could easily implement the logic necessary. For every "DAC" you run an N bit counter; at every cycle compare the counter value to some set target. As long as the counter is below the target, emit 1, above the target, emit 0. The output resolution of your DAC is equal to the bits of the counter. The output frequency of the square wave (which we want as high as possible, to make the low pass filter easier to impement), is cycle frequency / 2^N. You'd need a ~66MHz clock to get emit a 1kHz square wave from a 16 bit counter. ~666MHz for a 10kHz square wave. I think we'd want at least a 100kHz square wave.

**NOTE**: There's probably a better architecture for such things. You could probably [combine multiple outputs](https://en.wikipedia.org/wiki/Resistor_ladder) to reduce the demands, but that starts demanding more pins on the FPGA. We already need 1 per DAC.

I'm willing to assume that it is possible to make this part work, with some effort.

Now, comparators. We need a lot of them. Can we use purely digital FPGAs to implement analog comparators? In fact, we can. Many FPGAs have "differential" inputs, where they look at a pair of pins to determine if the input is 0 or 1. Instead of comparing the voltage coming in to some absolute reference, they instead compare two voltages to each other. If the P input exceeds the N input, then that's a 1. If the N input exceeds the P input, that's a 0. And that's great, that exactly what we need. We have to be careful to keep our inputs in the range the FPGA can tolerate, but I'm willing to assume that's possible.

Then what you want to do is, internal to the FPGA, have a very high resolution clock free running, at >=10MHz. Whenever one of these bits flip (and stays flipped for a couple of cycles) grab the value off that counter, and dump it, the bit flip direction, and an identifier for the pin into some queue which can be read out by a microcontroller. Pretty easy digital logic stuff.

Now, why didn't I pursue that?

We need 2 DACs and 2 comparators per sensor. The comparators are taking up two IO pins. That's 6 IO pins per sensor. Suppose we want to get 22 sensors onto a single FPGA, the same way my design gets 22 channels into a single microcontroller. That alone will consume 132 IO pins; there'd probably be a couple dozen power and debug pins, so we'd be looking at some >144 pin package. There are FPGAs in packages with leads, going up to about 240 total pins. Of the ones available from Digikey, they start at $16.  I'm not sure the cheap ones would have enough programmable logic in them for the task. It looks like the ~$30 parts would be more appropriate. (Why not unleaded packages, like BGAs? They basically require professional assembly. I realize the average person reading this is probably convinced they couldn't assemble the boards I've designed, but since they don't possess the skills necessary, they're not actually qualified to asses how hard it would be to acquire the skills.)

Developing "firmware" or whatever you want to call it for FPGAs is also a more specialized skill. I've done it, and could probably do it again, but it would dramatically limit the set of people who could participate in the project. If the STCubeIDE development environment and low-level C looks intimidating, VHDL/Verilog would be worse. FPGA manufacturers still like to charge (lots of) money for their software tools, another limitation.

## ASICs

If you could design and spin ASICs, cramming a bunch of DACs and comparators onto a chip would be trivial. You could use standard DAC designs, without the fast clocks, and the DAC could be directly attached to the comparator internally, so you'd just bring one pin out per sensor. One or two chips could cover all the sensors in a piano easily.

If you get the design right the first time the first chip will cost you >$10k, and the rest a few pennies each.

# Things that probably won't work, at all

## Analog differentiation of the sensor signal

Idea here is that you differentiate the position signal in analog circuitry, so your ADC converts voltages which are directly proportional to velocity.

The problem is that physically realizable differentiators have limited bandwidth. I'm about 95% sure that the bandwidth necessary to stabilize a differentiator of our signals would require a prohibitive GBW from the op amps used. (Prohibitive means something between "the op amps simply don't exist" and "maybe they exist but i can't afford to buy a single one, let alone 176".)

An ideal differentiator would be great, but this seems to be one of the many cases where we can't reach ideal.

We'd probably still need to measure the position signal with an ADC. So we've doubled our ADC channel requirements. They might not all need to be measured very quickly, so that would "help". (Basically it adds enough extra complexity that I'm unwilling to take the time to bring that 95% above to 99.9%, because then I'd still have this hassle to deal with.)