# Doing a Full Air Measurement

This code results in a W matrix that describes the air measurement. This W matrix should be saved into a hdf5 file so it can be used in the data analysis of the sample measurement. It will be used to find the Mueller Matrix of the sample. 

**[ ] = MM_Calibration(calibrationFilePath, xBegROI, xEndROI, yBegROI, yEndROI, LambdaList, nSteps)**

## RunMMCalibration.m
> _Summary_
>This script is designed so you can write in all the inputs of the MM_Calibration function and run the function without typing into the command line. The MM_calibration function may need to be edited in the plot amplitude fits section depending on which wavelength graph is needed.


>_Input_
>* file path to the h5 file that was created in the wavelength sweep, ROI pixels (usually the middle 10x10 section, list of wavelengths needed (same as in wavelength sweep), nSteps is 64)

>_Output_
>* W matrix, caldata matrix used to calculate the fit parameters, normalized root mean square deviation for each fit, number of pixels.

>Notes
>* This function has better fits using it at one wavelength at a time, but the fitting parameters will vary 
