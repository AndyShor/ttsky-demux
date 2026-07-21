![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg) ![](../../workflows/test/badge.svg) ![](../../workflows/fpga/badge.svg)

# This is an ASIC project created as a part of Zero to ASIC course for submission to SKY130 fab

[Zero to ASIC](https://www.zerotoasiccourse.com/) is a fantastic course that lets everyone to create their own little Aplication Specific Integrated Circuit 
(ASIC) chip all the way through, from HDL code up to an actual chip manufactured and packaged on a PCB.

## ASIC details

This ASIC is designed to control [ADG732](https://www.analog.com/en/products/adg732.html) demultiplexer chip from Analog Devices. ASIC takes internal clock signal of 10 MHz.
Divides it to 1 Hz. At this divided frequency the ASIC increments address value on a 5-bit bus ( using only 25 channels)
and then activates chip select signal (cs) for ADG732 that when on the next clock cycle it receives write (wr) signal
and updates the output channel connected to the input based on the value of the 5-bit address bus.
This task came from the practical need of testing 25 channel cable assemblies with origignal idea to visualize active channels
by LEDs on both sides of the cable assembly, hence frequency division to a human-friendly visual control range.
It's nice on the chip, but makes *.vcd files the size of movies in my teens.

## Related projects

Before submission to the fab shuttle the project was benchmarked on an FPGA dev board using PMOD LED to visualize 5-bit bus.
It was also tested on actual ADG732 chip on a breakout board. Look at the [fpga_demux repo](https://github.com/AndyShor/fpga_demux)

## Preview
 This is rendered preview of this tiny chip created as a part of submission process (Sep 2025)

![render](/docs/img/ASIC_7_cropped.png)

## Update

After about 10 months (mid-July 2026) the shuttle was completed and packaged ASICs were delivered to
participants. See the timeline of the shuttle on the screnshot below.

![render](/docs/img/shuttle_run.png)


## Bring up

The QFN packaged chip on a breakout board can be controlled using TinyTapeout
commander App. On this chip, this ASIC is project 421 set to 10 MHz 
clock frequency. See parameters on images below.

For functionality check I used ADG732 on a self made breakout board developped
during FPGA validation ( see [fpga_demux repo](https://github.com/AndyShor/fpga_demux)). The ADG732 demultiplexer chip switches one input IO to 
25 possible output IOs according to a 5-bit address and a trigger signal coming from the controlling ASIC.

A handheld scope is connected to one of the outputs and green LED shining on the photo to the next one. Scope shows a high signal on a pin for about 1 second,
then going to low, while the next pin with green LED is set to high.
This is exactly the functionality the ASIC was designed to provide.

![render](/docs/img/ASIC_cropped_resized.jpg)

## Final words

Keep calm and make ASICs

