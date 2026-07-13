Welcome to the MiP Power Up: D1 mini wiki!

Here you will find the installation instructions for the MiP Power Up: D1 mini adapter board.  The MPU: D1 mini is a custom circuit board to adapt the Wemos D1 mini and clones to the serial port on a WowWee Labs MiP robot, adding Internet connectivity.

Table of contents
1. [Required reading](#required-reading)
1. [Parts](#parts)
2. [Limitations](#limitations)
3. [Connecting the hardware](#connecting-the-hardware)
4. [Blink](#blink)
5. [Next steps](#next-steps)


## Required Reading
Ninety-five percent of what you need to know to install the Mip D1 mini pack can be learned by reading Sparkfun's guide, [Hacking the MiP - ProMini Pack](https://learn.sparkfun.com/tutorials/hacking-the-mip---promini-pack/all).  The MPU is based on Sparkfun's original ProMini Pack and installation is nearly identical.

## Parts
* [4-pin ZH JST connector with wires](https://www.amazon.com/gp/product/B06XYNBPN5/ref=oh_aui_search_detailpage?ie=UTF8&psc=1).
* The [Wemos D1 mini](https://wiki.wemos.cc/products:d1:d1_mini) or a compatible board.
* The [MPU: D1 mini](https://github.com/Tiogaplanet/MPU_D1_mini).
   * 4-pin ZH JST female connector (these come with the JST wires linked above).
   * 2x female headers, 8-pin.
   * Right-angle female pin header, 2-pin, optional for the debugging port.
* An FTDI adapter, optional for the debugging port.

## Assembly
Prior to following the instructions in Sparkfun's guide, you must solder your own components to the MPU: D1 mini.  All parts are listed above and are through-hole components and easy for the beginner to solder.

Once everthing is soldered up, follow Sparkfun's guide, remembering to reinstall MiP's arms.