Here you will find the installation instructions for the MiP Power Up: D1 mini.  The MiP Power Up, or MPU, is a custom circuit board to adapt the Wemos D1 mini and clones to the serial port on a WowWee Labs MiP robot, adding Internet connectivity.

Table of contents
1. [Required reading](#required-reading)
1. [Parts](#parts)
2. [Assembly](#assembly)
5. [Next steps](#next-steps)

## Required Reading
Ninety-five percent of what you need to know to install the MPU can be learned by reading Sparkfun's guide, [Hacking the MiP - ProMini Pack](https://learn.sparkfun.com/tutorials/hacking-the-mip---promini-pack/all).  The MPU is based on Sparkfun's original ProMini Pack and installation is nearly identical.

Check out these excellent guides, too.
* Macetech's [Quick tear-down guide](http://macetech.com/blog/node/126).
* Adamgreen's post, [What's inside my MiP](https://github.com/adamgreen/MiP#whats-inside-my-mip).

## Parts
* [4-pin ZH JST connector with wires](https://www.amazon.com/gp/product/B06XYNBPN5/ref=oh_aui_search_detailpage?ie=UTF8&psc=1).
* The [Wemos D1 mini](https://wiki.wemos.cc/products:d1:d1_mini) or a compatible board.
* The [MPU: D1 mini](https://github.com/Tiogaplanet/MPU_D1_mini).
   * 4-pin ZH JST female connector (these come with the JST wires linked above).
   * 2x female headers, 8-pin.
   * Right-angle female pin header, 2-pin, optional for the debugging port.
* An FTDI adapter, optional for the debugging port.
* 3x [screws](https://www.sparkfun.com/products/10452?_ga=2.199460264.746721713.1533932589-1633735619.1527506293) (1/2", 4-40) to attach the MPU circuit board to MiP's battery pack.
* 3x [nuts](https://www.sparkfun.com/products/10454?_ga=2.4976437.746721713.1533932589-1633735619.1527506293) (4-40)
* 3x [screws](https://www.sparkfun.com/products/13227) (M3 x 12mm) to install the assembled MPU and battery pack in MiP.

## Assembly
Prior to following the instructions in Sparkfun's guide, you must solder your own components to the MPU.  All parts are listed above, are through-hole components, and are easy for the beginner to solder.

Once everything is soldered up, follow Sparkfun's guide, remembering to reinstall MiP's arms.

## Next steps
Visit the [MPU: D1 mini library](https://github.com/Tiogaplanet/MPU_D1_mini_lib) to download and install the board's supporting Arduino IDE library.