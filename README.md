[![CERN License](https://img.shields.io/badge/license-CERN%20OHL--W--V2-blue)](license/cern_ohl_w_v2.txt)
### Description
An adapter for the N64's "EXT" port located on the underside of the console.

The EXT port uses a female mezzanine connector with a pitch of 2.50mm and an opening of ~2.6mm by ~65.2mm. Compatible connectors don't appear to exist for these particular dimentions and pin count (likely a result of Nintendo's "security through obscurity" mindset of the era.) However, it's possible to manufacture a connector using a pair of standard-sized PCBs sandwiched together.

While this project's design is original, this idea was first used by Bung Enterprises Ltd in the [Doctor V64](https://n64brew.dev/wiki/Doctor_V64).

_NOTE: This project has not yet been fully tested!_

### Design Files and BOM

There are two sets of board files. In order to produce the 2.6mm thickness required for the adapter this design uses one 1.2mm PCB and one 1.6mm PCB; both of which are standard PCB thicknesses.

Latest gerber files can be found in `/hardware/section-1.2mm/out/` and `/hardware/section-1.6mm/out/`.

In order to connect the two PCBs together, **two** 25-pin 2.5**4**mm pin headers can be used (or one double-row header, however this tends to be more expensive.)

Optionally, there is also a spot for a cartridge connector. This connector is intended for standard N64 cartridges, and thus expects a 2.5**0**mm pin pitch just like the original. Sourcing these can be tricky but you can try looking on aliexpress. Sanni's cartdumper appears to use [this from JDC](https://www.aliexpress.us/item/3256803845846403.html).

### JLCPCB Ordering
Single PCB, 1.2mm and 1.6mm thicknesses (respectively), HASL finish (or better), 1oz copper weight, and using a specified location for the order number (currently option is called "Mark on PCB".) PCB Color can be anything. Use default for remaining options.

![preview of finished product](preview1.png)
![preview of finished product](preview2.png)
