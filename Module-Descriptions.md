# Overview of COMAPreduce Modules

Modules are listed as sub-headings, and the available Classes are listed underneath. To invoke a Class in a parameter file simply add
```
order = OtherModule.OtherClass,Module.Class
```

Non-callable Classes are given a (Not callable) suffix.

### BaseClasses

* [DataStructure](https://github.com/SharperJBCA/COMAPreduce/blob/942d9769511450d78d99a584f5588f004835e626/comancpipeline/Analysis/BaseClasses.py#L9) - Bare bones class for designing a new data analysis module.
* [H5Data](https://github.com/SharperJBCA/COMAPreduce/blob/942d9769511450d78d99a584f5588f004835e626/comancpipeline/Analysis/BaseClasses.py#L49) - Primary interface between the HDF5 libraries, designed to hide away a lot of the MPI complexity. (Not callable)

### Calibration

* [CoordOffset](https://github.com/SharperJBCA/COMAPreduce/blob/942d9769511450d78d99a584f5588f004835e626/comancpipeline/Analysis/Calibration.py#L14) - Adds a user defined timing offset (seconds) to the files UTC times and recalculates celestial coordinates.
* [RefractionCorrection](https://github.com/SharperJBCA/COMAPreduce/blob/942d9769511450d78d99a584f5588f004835e626/comancpipeline/Analysis/Calibration.py#L150) - Applies refraction correction from SLALIB to elevations and recalculates celestial coordinates.
* [FillPointing](https://github.com/SharperJBCA/COMAPreduce/blob/942d9769511450d78d99a584f5588f004835e626/comancpipeline/Analysis/Calibration.py#L189) - If a file does not having any sky coordinates, this will generate them and add them to the level 1 file.
* [DownSampleFrequency](https://github.com/SharperJBCA/COMAPreduce/blob/942d9769511450d78d99a584f5588f004835e626/comancpipeline/Analysis/Calibration.py#L285) - Resample the a data file along the frequency direction by a fixed _factor_.
* [AmbLoadCal](https://github.com/SharperJBCA/COMAPreduce/blob/942d9769511450d78d99a584f5588f004835e626/comancpipeline/Analysis/Calibration.py#L398) - Apply the nearest ambient load calibration measurement to this observation using NN interpolation.
* [JupCal](https://github.com/SharperJBCA/COMAPreduce/blob/942d9769511450d78d99a584f5588f004835e626/comancpipeline/Analysis/Calibration.py#L711) - Apply the nearest Jupiter calibration measurement to this observation using NN interpolation.
* [AmbientLoad2Gain](https://github.com/SharperJBCA/COMAPreduce/blob/942d9769511450d78d99a584f5588f004835e626/comancpipeline/Analysis/Calibration.py#L511) - Calculate the per frequency calibration factor for the number of K per raw units for a calibration vane observation.
 
### SourceFitting

* [FitSource](https://github.com/SharperJBCA/COMAPreduce/blob/942d9769511450d78d99a584f5588f004835e626/comancpipeline/Analysis/SourceFitting.py#L92) - Base source fitting routine. Fits a 2D gaussian to a source a specified position on the sky. Produces plots of fits for inspection.
* [FitPlanet](https://github.com/SharperJBCA/COMAPreduce/blob/942d9769511450d78d99a584f5588f004835e626/comancpipeline/Analysis/SourceFitting.py#L973) - Like FitSource but for ephemeris objects.
* [FitSourceAlternateScans](https://github.com/SharperJBCA/COMAPreduce/blob/942d9769511450d78d99a584f5588f004835e626/comancpipeline/Analysis/SourceFitting.py#L379) - Fits source for CW and CCW azimuth scans separately.
* [FitMultiSourceAlternateScans](https://github.com/SharperJBCA/COMAPreduce/blob/942d9769511450d78d99a584f5588f004835e626/comancpipeline/Analysis/SourceFitting.py#L711) - Fits for multiple sources in the CW and CCW azimuth scans separately. Each source observations is expected to be separated by cal. vane injections.

### Simulations

* [SimulateSource](https://github.com/SharperJBCA/COMAPreduce/blob/942d9769511450d78d99a584f5588f004835e626/comancpipeline/Analysis/Simulations.py#L24) - Simulate a point source in the TOD.
* [SimulateNoise](https://github.com/SharperJBCA/COMAPreduce/blob/942d9769511450d78d99a584f5588f004835e626/comancpipeline/Analysis/Simulations.py#L56) - Simulate 1/f and white noise in the TOD.

### Massaging 

* [CheckDsetSizes](https://github.com/SharperJBCA/COMAPreduce/blob/942d9769511450d78d99a584f5588f004835e626/comancpipeline/Analysis/Massaging.py#L13) - Check if the dimensions of any given array in the data have changed (e.g. after invoking DownSampleFrequency) and update internally.
* [CopyDsets](https://github.com/SharperJBCA/COMAPreduce/blob/942d9769511450d78d99a584f5588f004835e626/comancpipeline/Analysis/Massaging.py#L35) - Copy all remaining, unprocessed Level 1 groups/datasets/attributes to the new reduced dataset.
