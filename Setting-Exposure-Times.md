# Solving for Exposure Time

This function results in a Counts vs Exposure plot that can be used to determine the maximum exposure time for a specific wavelength.

## solve_exposure.m
**[ ] = solve_exposure(wavelength,COMmono,vid)**
> _Summary_
>This script is designed to help estimate the best exposure time for a specific wavelength to use in an air calibration measurement. The script can be edited with a new range of exposure times. The resulting plot needs to extend far enough to see where the plot levels off. The maximum exposure should be chosen several counts below where it levels off. This is necessary to choose the optimal exposure times that produces maximum counts without the image being overexposed.

>_Input_
>* wavelength 

>_Output_
>* average count vs exposure [s] plot