# Performing a Wavelength Sweep

This function results in an hdf5 file of the full sweep of an array of wavelengths and exposures, for the purpose of performing an air calibration measurement.

**[ ] = wavelengthSweep(fn, wavelength, exposure, vid, num_meas, COMmono, ups, framesPerTrigger)**

## samplerun.m
> _Summary_
>This script is designed to run the wavelength sweep function. You should not have to edit anything in this function. In the samplerun.m script, write a new file path, input the array of wavelengths and exposures, and run the script. 


>_Input_
>* wavelength array and exposure array

>_Output_
>* hdf5 file