# Monochromator Control

These functions control the monochromator

## initializeMono
**COMmono = initializeMono()**
> _Summary_
>This script is designed to initialize the monochromator and then query and display the current wavelength. 

>_Input_
>* none

>_Output_
>* **COMmono** (COM object) - a serial port object used to interface with the monochromator

## changeWavelength
**[ ] = changeWavelength(COMmono,wavelength)**
> _Summary_
>This script is changes the center wavelength of the monochromator. 

>_Input_
>* **COMmono** (COM object) - a serial port object used to interface with the monochromator
>* **wavelength** (double) - the new wavelength in nm

>_Output_
>* none