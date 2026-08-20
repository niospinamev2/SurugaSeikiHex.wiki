# Routines

The `routines/` folder contains workflows for operating the Suruga-Seiki platform and the associated optical instruments. The scripts are executed directly and may therefore move axes, start alignment procedures, and write results to disk.

> **Safety.** Before running a routine, make sure that the system is properly connected, that there are no obstacles along the travel path, and that the reference position specified by the routine is correct. Always review the configuration parameters at the beginning of the file.

## Available routines

| Routine | Purpose | Main Output |
| --- | --- | --- |
| [OSAWalkthrough](https://github.com/niospinamev2/SurugaSeikiHex/wiki/OSAWalkthrough) | Step-by-step tutorial for connecting the OSA, configuring a sweep, visualizing spectra, and saving the acquired data. | Wavelength and power traces in `data_OSA/`/
| [RasterScan](https://github.com/niospinamev2/SurugaSeikiHex/wiki/RasterScan) | Raster scan with an HTML heatmap and optional centering on the maximum signal. | Profiles, `metadata.json`, and `heatmap.html` |

## Common Conventions

* Axis coordinates are specified in micrometers (µm), unless otherwise indicated by the instrument.

* Waveguide lists are defined as relative offsets from the `WG0` origin.

* Scan routines create timestamped folders to prevent previously acquired measurements from being overwritten.
