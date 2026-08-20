# OSA Walkthrough

This routine provides a practical introduction to acquiring optical spectra with an Optical Spectrum Analyzer (OSA) through the `osa_simple.py` library. It is intended for users who are starting to work with the OSA and focuses on the measurement workflow rather than on SCPI, PyVISA, or the internal driver implementation.

The routine establishes communication with the instrument, configures the sweep parameters, executes a measurement, retrieves the acquired trace, and displays the optical spectrum. It also includes an example for acquiring and saving several measurements automatically, with basic error handling for individual failed sweeps.

By the end of the routine, the user can connect to the OSA, configure a wavelength sweep, retrieve wavelength and power data, visualize the trace, save it to disk, and close the instrument connection safely.

> **Safety note:** Before executing the routine, confirm that the OSA is powered on, connected to the expected VISA resource, and available on the laboratory network. Review the configured sweep range and sensitivity before starting a measurement.


## Importing the OSA driver

**Objective:**
Import the `YeniOSA` driver used to communicate with the Optical Spectrum Analyzer.

Two import options are available:

* **Recommended option:** Import the installed driver from the `pic_upv` package.

```python
from pic_upv.osa_simple import YeniOSA
```

* **Local-development option:** Import directly from `osa_simple.py` when editing that local file and testing its changes.

```python
from osa_simple import YeniOSA
```

The routine also uses Matplotlib to display the acquired spectrum and `datetime` when saving multiple measurements with timestamped filenames.


## `connect()`

**Objective:**
Create an OSA driver instance and establish communication with the instrument.

```python
osa = YeniOSA()
osa.connect()
```

`YeniOSA()` creates the driver object. The `connect()` method opens the configured VISA connection and prepares the driver to send SCPI commands to the OSA.

If the default instrument address is not appropriate for the current setup, configure the required resource address when creating the driver, as described in [osa_simple](osa_simple).


## `setup_sweep()`

**Objective:**
Configure the basic parameters of the optical spectrum measurement.

The routine defines the following sweep parameters:

* `CENTER`: central wavelength of the sweep, in nm.
* `SPAN`: total wavelength range to sweep, in nm.
* `RESOLUTION`: OSA resolution bandwidth, in nm. Lower values provide more spectral detail but can increase the sweep time.
* `SENSITIVITY`: detector sensitivity level, in dBm. This setting affects the measurement noise floor.

The values are sent to the OSA with `setup_sweep()`:

```python
CENTER = 1550
SPAN = 90
RESOLUTION = 0.2
SENSITIVITY = -70

osa.setup_sweep(
    center_nm=CENTER,
    span_nm=SPAN,
    resolution_nm=RESOLUTION,
    sensitivity_dbm=SENSITIVITY,
)
```

The configured center wavelength and span determine the spectral region that will be measured. The resolution and sensitivity should be selected according to the expected spectral features and the required acquisition time.


## `run_sweep()` and `get_trace()`

**Objective:**
Execute a sweep, wait for it to finish, and retrieve the measured optical spectrum.

`run_sweep()` starts the measurement and monitors its progress. Once the sweep has completed, `get_trace()` retrieves the wavelength and power data for the selected trace.

```python
osa.run_sweep(
    trace=1,
    averages=1,
    progress_poll_s=0.5,
    start_delay_s=2.0,
)

trace = osa.get_trace(
    trace=1,
    metadata_poll_s=0.2,
    metadata_retries=5,
)
```

The most relevant parameters are:

* `trace`: OSA trace number to acquire.
* `averages`: number of sweeps averaged by the instrument.
* `progress_poll_s`: time interval, in seconds, between progress checks while the sweep is running.
* `start_delay_s`: waiting time, in seconds, after starting the sweep.
* `metadata_poll_s`: time interval, in seconds, between attempts to read the trace metadata.
* `metadata_retries`: maximum number of attempts to read the trace metadata.

The OSA can require additional processing time after it reports 100% sweep completion. If `get_trace()` raises `VI_ERROR_TMO (-1073807339): Timeout expired before operation completed`, increase `metadata_poll_s`, `metadata_retries`, or both values before repeating the measurement.

The returned `trace` contains the wavelength data in `trace.wavelength_nm` and the measured optical power in `trace.power_dbm`.


## Plotting the acquired trace

**Objective:**
Display the acquired optical spectrum using wavelength as the horizontal axis and optical power as the vertical axis.

```python
import matplotlib.pyplot as plt

plt.figure(figsize=(10, 5))
plt.plot(trace.wavelength_nm, trace.power_dbm)
plt.xlabel("Wavelength (nm)")
plt.ylabel("Power (dBm)")
plt.grid(True)
```

This plot provides a direct visual check of the acquired spectrum before saving or processing the data further.


## Automated multiple sweeps and `save_txt()`

**Objective:**
Repeat measurements automatically, handle errors for individual sweeps, and save each successfully acquired trace in a dedicated data folder.

The routine uses a loop to repeat the acquisition `N` times. Each iteration performs a sweep, retrieves the trace, and saves it with a timestamped filename in `data_OSA/`.

```python
from datetime import datetime

N = 2

for i in range(N):
    try:
        osa.run_sweep(trace=1, averages=1, progress_poll_s=0.5, start_delay_s=2.0)
        trace = osa.get_trace(trace=1, metadata_poll_s=0.2, metadata_retries=5)

        filename = f"data_OSA/test_{i + 1}_{datetime.now():%Y%m%d_%H%M%S}.txt"
        trace.save_txt(filename)

    except Exception as e:
        print(f"Sweep {i + 1} failed")
        print(e)
```

The `try`/`except` block allows the routine to report a failed acquisition without immediately stopping the remaining sweeps. `save_txt()` stores the trace data in a TXT file, and the timestamp prevents successive measurements from overwriting one another.

Ensure that the `data_OSA/` folder exists, or create it before executing the saving loop.


## `close()`

**Objective:**
Close the VISA connection after all measurements have been completed.

```python
osa.close()
```

Closing the connection releases the instrument resource and ensures that the measurement session ends cleanly. This step should be executed even when no data are saved.
