# SurugaSeikiHex

**SurugaSeikiHex** is a Python wrapper for controlling the **Suruga-Seiki automated photonic alignment system** through the official `srgmc.dll` library using `pythonnet`.

The library provides a high-level interface to communicate with the motion controller, operate individual axes, execute alignment routines, acquire scan profiles, and interact with the integrated optical power meter.

The core implementation resides in the `pic_upv.suruga` package, while the `tests`, `testWrapper`, and `routines` directories contain practical examples intended for operation with real hardware.

## Table of contents

* [**Routines**](https://github.com/niospinamev2/SurugaSeikiHex/wiki/Routines)
    * [RasterScan](https://github.com/niospinamev2/SurugaSeikiHex/wiki/RasterScan)
    * [OSAWalkthrough](https://github.com/niospinamev2/SurugaSeikiHex/wiki/OSAWalkthrough)  
    * [Automap](https://github.com/niospinamev2/SurugaSeikiHex/wiki/Automaper)
        * [testAutomap](https://github.com/niospinamev2/SurugaSeikiHex/wiki/testAutomap)
        * [checkPositionsAutomap](https://github.com/niospinamev2/SurugaSeikiHex/wiki/checkPositionsAutomap)
        * [moveAutomapOPM](https://github.com/niospinamev2/SurugaSeikiHex/wiki/moveAutomapOPM)
        * [moveAutomapOPM_OSA](https://github.com/niospinamev2/SurugaSeikiHex/wiki/moveAutomapOPM_OSA)
    * [Vertical coupling](Verticalcoupling)
        * [moveOPMVertical](https://github.com/niospinamev2/SurugaSeikiHex/wiki/moveOPMVertical)  
        * [testVerticalAlignment](https://github.com/niospinamev2/SurugaSeikiHex/wiki/testVerticalAlignment)   