# SurugaSeikiHex

**SurugaSeikiHex** is a Python wrapper for controlling the **Suruga-Seiki automated photonic alignment system** through the official `srgmc.dll` library using `pythonnet`.

The library provides a high-level interface to communicate with the motion controller, operate individual axes, execute alignment routines, acquire scan profiles, and interact with the integrated optical power meter.

The core implementation resides in the `pic_upv.suruga` package, while the `tests`, `testWrapper`, and `routines` directories contain practical examples intended for operation with real hardware.
