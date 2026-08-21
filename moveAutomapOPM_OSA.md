# moveAutomapOPM_OSA

Characterizes the devices defined by AutoMapper by combining Suruga platform movement, automatic alignment, an average optical power measurement using the OPM, and spectrum acquisition with the OSA.

Source code: [moveAutomapOPM_OSA.py](https://github.com/niospinamev2/SurugaSeikiHex/blob/main/rutinas/moveAutomapOPM_OSA.py).

<figure>  
    <center> 
        <img src="./Images/Routines/Automap/moveAutomapOPM_OSA-Setup.png" style="width:100%"> 
        <figcaption style="text-align: justify;"> 
        <i> <b> Fig. 1. </b> Experimental setup for automated optical measurements. The SLD source provides the optical signal to the DUT through a fiber optic coupler, while 90% of the signal is directed to the DUT and 10% is monitored by the OPM. The Suruga Seiki stages position the DUT, and the OSA and OPM acquire the optical response. The measurement instruments and motion controller are controlled from the PC through the Ethernet network and DA1100 interface. </i> </figcaption> 
    </center> 
</figure>

## Workflow

1. Loads the chip layout and measurement plan from Excel.

2. Connects to the Suruga platform, OPM, and OSA, and configures the spectral sweep.

3. Loads or saves the `WG0` origin in `origin2.txt`.

4. For each device and repetition, positions `x1` and `x2` based on the corresponding input and output waveguides.

5. Aligns the left and right arms.

6. Runs an OSA sweep, retrieves the trace, and averages ten power readings.

7. Saves the trace along with the device, ports, optical power, and repetition number as metadata.

8. Returns to `WG0` and closes the OSA connection.

## Relevant Configuration

| Parameter                          |                Initial Value | Description                                                                         |
| ---------------------------------- | ---------------------------: | ----------------------------------------------------------------------------------- |
| `DEBUG_MODE`                       |                       `True` | Requests manual confirmations; when set to `False`, the routine runs automatically. |
| `USE_SAVED_ORIGIN` / `SAVE_ORIGIN` |             `False` / `True` | Control whether the origin stored in `origin2.txt` is loaded or saved.              |
| `EXCEL_FILE`                       | `chipMaps/SurugaTest01.xlsx` | Chip layout and AutoMapper measurement plan.                                        |
| `num_repeticiones`                 |                          `1` | Number of complete passes through the measurement plan.                             |
| `CENTER` / `SPAN`                  |              1550 nm / 90 nm | OSA spectral window.                                                                |
| `RESOLUTION` / `SENSITIVITY`       |             0.2 nm / -65 dBm | OSA resolution and sensitivity.                                                     |
| `channel`                          |                          `1` | Power meter channel.                                                                |

## Results

For each device, the routine saves a trace to:

`data/<date>/medicion_<repetition>_<device>_<input>_<output>.txt`

The file contains the spectral data and metadata including the device, ports, average optical power, and repetition number.

## Precautions

With `DEBUG_MODE=True`, the routine pauses before the OSA sweep, between devices, and before returning to the origin. Before using automatic mode, validate the movements with [checkPositionsAutomap](https://github.com/niospinamev2/SurugaSeikiHex/blob/main/rutinas/checkPositionsAutomap.py), verify the origin, and confirm that the OSA VISA resource is available.
