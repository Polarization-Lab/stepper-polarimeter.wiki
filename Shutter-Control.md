# Shutter Control

There are 2 shutters associated with the stepper : 
1. a shutter internal to the monochromator controlled by the `shutter` function
2. an external shutter placed before the beam splitter and reference detector controlled by the NI DAQ controlled by `NI_shutter`

The shutter internal to the axometrics is not designed to be repeatedly closed and opened and thus _**should not**_ be used to take dark field measurements. The control function is included for completeness but should only be utilized in rare circumstances when indicated by the manufacturer as it can become stuck. The external shutter is used for all dark field measurements.

## NI_shutter
**[ ] = NI_shutter(position)**
> _Summary_
>This script opens and closes the external shutter using the NI DAQ. 

>_Input_
>* **position** (bool). If true, the shutter will open, if false, the shutter will close

>_Output_
>* none

## shutter
**[successQ] = shutter(COMmono,openQ)**
> _Summary_
>**WARNING** this will close the monochromator shutter. Do not use unless indicated by axometrics for calibration or transportation. 

>_Input_
>* **COMmono** (COM object) - a serial port object used to interface with the monochromator
>* **openQ** (bool) - If true, the shutter will open, if false, the shutter will close

>_Output_
>* **successQ** (bool) returns true if the operation is successful. Note that after repeated usage the motor can become stuck and the monochromator will falsely return a success. For this reason, do not use this function.