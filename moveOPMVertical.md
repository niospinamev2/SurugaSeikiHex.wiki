# moveOPMVertical

## Output CSV

**Objective:**
Create a timestamped CSV file containing the measurement results and the final stage/alignment state for each waveguide and repetition.

The routine creates a file named `vertical-YYYY-MM-DD_HH-MM-SS.csv` in the `data/` directory. Each row corresponds to one waveguide measurement within a given repetition and contains the following fields:

* `Fecha`: timestamp of the measurement.
* `Repeticion`: index of the complete waveguide cycle.
* `Waveguide`: waveguide identifier.
* `Power_dBm`: mean value of the ten power-meter readings.
* `x1`, `y1`, `z1`: final coordinates of the left arm.
* `status_left`: completion status returned by the left-arm alignment routine.
* `x2`, `y2`, `z2`: final coordinates of the right arm.
* `status_right`: completion status returned by the right-arm alignment routine.

The CSV structure is therefore:

```text
Fecha,Repeticion,Waveguide,Power_dBm,x1,y1,z1,status_left,x2,y2,z2,status_right
2026-07-31 15:16:35,1,WG0,-38.10252923080309,-25004.68,5000.41,-29996.79,Success,-24993.24,5019.585,-30004.0,Success
2026-07-31 15:16:57,1,WG1,-40.728775756851455,-25132.43,5000.41,-29997.63,Success,-25119.18,5019.585,-30004.66,Success
2026-07-31 15:17:16,1,WG2,-40.80448824242542,-25259.71,5000.41,-29998.31,Success,-25247.25,5019.585,-30004.8,Success
...
```

This format was selected instead of storing only the final measurement values because it preserves detailed information about the evolution of the alignment process. In particular, the final coordinates of both arms and their corresponding status are recorded for every waveguide and repetition. This makes it possible to inspect the alignment performance throughout the measurement sequence, identify potential deviations or unsuccessful alignments, and analyze how the stage positions evolve over successive repetitions.

The CSV structure also facilitates the post-processing and selection of specific waveguides according to the parameter of interest. For example, the power measurements corresponding to `WG0` can be extracted directly using:

```python
power = df[df["Waveguide"] == "WG0"]["Power_dBm"]
```

Once a complete repetition has finished, the routine returns both arms to the `WG0` origin using `move_xy_safe()`. This ensures that the system is returned to a known reference position before starting the next repetition.

<figure> 
    <center>
        <img src="./Images/Routines/VerticalCoupling/moveOPMVertical/WG0.png" style="width:100%">
        <figcaption style="text-align: justify;">
        <i> <b> Fig. 1. </b> Pending. </i> </figcaption>
    </center>
</figure>

<figure> 
    <center>
        <img src="./Images/Routines/VerticalCoupling/moveOPMVertical/WG1.png" style="width:100%">
        <figcaption style="text-align: justify;">
        <i> <b> Fig. 1. </b> Pending. </i> </figcaption>
    </center>
</figure>

<figure> 
    <center>
        <img src="./Images/Routines/VerticalCoupling/moveOPMVertical/WG2.png" style="width:100%">
        <figcaption style="text-align: justify;">
        <i> <b> Fig. 1. </b> Pending. </i> </figcaption>
    </center>
</figure>

<figure> 
    <center>
        <img src="./Images/Routines/VerticalCoupling/moveOPMVertical/WG3.png" style="width:100%">
        <figcaption style="text-align: justify;">
        <i> <b> Fig. 1. </b> Pending. </i> </figcaption>
    </center>
</figure>