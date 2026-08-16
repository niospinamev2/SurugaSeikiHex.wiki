# RasterScan

The routine performs a two-dimensional raster scan by moving along a selected axis while acquiring a profile along the perpendicular axis at each scan position. For example, when the X axis is selected as the scan axis, the system moves along X according to the specified scan step and acquires a Z-profile at each X position. This approach is particularly useful for vertical coupling measurements, where the optical power distribution can be characterized as a function of the X and Z positions.

During the scan, the profiles acquired using the Suruga Seiki utilities can be saved for further analysis. The acquired data are then cleaned by removing invalid or irrelevant samples that could interfere with the generation of the heatmap. The processed profiles are interpolated onto a common grid and used to generate an interactive heatmap representing the measured power distribution.

Once the scan is complete, the routine identifies the global maximum power measured within the scanned area and, if enabled, automatically moves the arm to the corresponding X and Z position.

## `clean_profile_data()`

**Objective:**
Clean and prepare the data acquired by the profile function for further processing.

This function receives the complete dictionary returned by `profile.get_profile_data()` and extracts only the variables required for the raster scan:

* `main_position`: the position of the axis being profiled.
* `signal1`: the measured optical signal.

The function then performs the following operations:

1. Converts the extracted data into NumPy arrays.
2. Removes invalid samples, including:

   * Non-finite position values.
   * Non-finite signal values.
   * Samples where the position is equal to zero.
3. Sorts and reorganizes the remaining samples according to their position.

The function **does not modify or save the original profile data**. Its purpose is to generate a cleaner and more manageable representation of the acquired data, which can then be used for further processing, particularly for generating the heatmap with `create_heatmap()`.


## `save_profile_txt()`

**Objective:**
Preserve the complete profile data acquired during the measurement, together with the experimental parameters required to document and reproduce the measurement.

This function receives the complete dictionary returned by `profile.get_profile_data()`, including the following variables:

* `main_position`: position of the main axis during the profile.
* `sub1_position`: position of the first secondary axis.
* `sub2_position`: position of the second secondary axis.
* `signal1`: first measured signal.
* `signal2`: second measured signal.

In addition to the acquired data, the function constructs a header containing the experimental parameters and the stage positions at the time of acquisition:

* **Date:** Date and time of the measurement.
* **Center X:** X-axis center position.
* **Center Z:** Z-axis center position.
* **Arm:** Selected measurement arm or configuration.
* **Scan axis:** Axis along which the raster scan is performed.
* **Scan width:** Total width of the scan.
* **Scan step:** Distance between consecutive scan positions.
* **Profile axis:** Axis along which the profile is acquired.
* **Profile range:** Total range covered by the profile.
* **Profile speed:** Speed used during profile acquisition.

The function then stores the complete dataset and the associated metadata in a **tab-separated TXT file** using NumPy's `np.savetxt()` function.

Unlike `clean_profile_data()`, this function does **not remove, filter, or reorganize the acquired samples**. Its purpose is to preserve the original measurement data as completely as possible, while providing the experimental metadata necessary to identify and reproduce the measurement.

The resulting TXT file therefore contains both the **raw profile data** and the **measurement parameters** associated with its acquisition.



<!-- Prueba comentario -->
