# moveAutomapOPM

Automatically iterates through the measurements defined by AutoMapper, positions the fibers at the input and output waveguides, performs alignment on both arms, and measures the average optical power using the optical power meter (OPM).

Source code: [moveAutomapOPM.py](https://github.com/niospinamev2/SurugaSeikiHex/blob/main/rutinas/moveAutomapOPM.py). 

<figure>  
    <center> 
        <img src="./Images/Routines/Automap/moveAutomapOPM-Setup.png" style="width:100%"> 
        <figcaption style="text-align: justify;"> 
        <i> <b> Fig. 1. </b> Experimental setup for automated optical power measurements. The SLD source provides the optical signal to the device under test (DUT), while the Suruga Seiki stages control the position of the DUT during the measurement. The optical output is directed to the optical power meter (OPM), which measures the transmitted optical power. The OPM and Suruga Seiki controller are connected to the PC, enabling automated stage control and optical power acquisition. </i> </figcaption> 
    </center> 
</figure>

## Workflow

1. Loads the measurement plan from the AutoMapper Excel file.

2. Connects to the Suruga platform and creates controllers for `x1`, `x2`, alignment, and the power meter.

3. Loads `origin.txt` or uses the current position as the `WG0` origin.

4. For each device, calculates the absolute positions of both arms and moves `x1` and `x2`.

5. Performs a *flat* alignment on the left arm followed by another alignment on the right arm.

6. Reads ten samples from the OPM, calculates their average, and displays the result in the console.

7. Requests confirmation before continuing and, once all measurements are completed, returns to `WG0`.

## Relevant Configuration

| Parameter                          |                  Initial Value | Description                                         |
| ---------------------------------- | -----------------------------: | --------------------------------------------------- |
| `EXCEL_FILE`                       |     `chipMaps/SurugaTest.xlsx` | Chip layout and measurement plan.                   |
| `USE_SAVED_ORIGIN` / `SAVE_ORIGIN` |               `True` / `False` | Control whether `origin.txt` is loaded or saved.    |
| `ORIGIN_FILE`                      |                   `origin.txt` | File containing the X1 and X2 coordinates of `WG0`. |
| `flat_left` / `flat_right`         | - | Alignment parameters for each arm.                  |

## Results

The average optical power for each device is printed to the console. The routine does not save the measurement values to a file.

## Precautions

The routine moves both arms and requires manual confirmation between measurements. Verify the position plan using [checkPositionsAutomap](https://github.com/niospinamev2/SurugaSeikiHex/blob/main/rutinas/checkPositionsAutomap.py) before running it.
