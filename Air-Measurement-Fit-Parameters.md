# Fit to Air Measurement

This code results in fit parameters that describes the air measurement. This will be saved into the air measurement hdf5 file under a new group /cal so it can be used in the data analysis of the sample measurement. It will be used to find the W Matrix of the system. 

**[ROIdata,angle_hat]=GenFit2AirMeasVar2(fn,rep)**

>_Input_
>* file path to the air measurement and the amount of time you wish to run the code to find the best fit. After the code has been executed, you will the select the desired ROI

>_Output_
>* The following fit parameters: PSG/PSA retardance slope, PSG/PSA retardance intercept, PSG/PSA theta, PSA LP, Amp, and ROI


