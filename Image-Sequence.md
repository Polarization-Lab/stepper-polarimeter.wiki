# Image Sequence 

This section details functions which perform the stepper measurement sequence. The process for generating the 64 measurements at each wavelength is summarized:

1. Configure the wavelength measurement
> * Choose the appropriate exposure
> * Choose the number of frames to collect per configuration 
2. Take the Dark Field Image
> * Home PSA and PSG Motors <br/>
> * Close the Sutter, take a dark-field image and reference measurement<br/>
> * Open the Shutter<br/>
3. Move the PSA/PSG to the first position
> * Take an image and reference data<br/>
> * Save collected data in the HDF5 files 

## wavelengthSweep
**[ ] = wavelengthSweep(fn,wavelength, exposure , vid, num_meas, COMmono,COMdmm, xps, framesPerTrigger)**
> _Summary_
>This function preforms the measurement sequence which acquires all the data needed to reconstruct a Mueller Matrix image, as described in the above section. While it has no outputs, it will allocate and then write the data to an HDF5 file. These written files are listed below in the File Output section.
>_Input_
>* name (str) the name of the .h5 file including the file path. An example is  `'c:/Stepper Data/My Folder/measurement_name-date.h5'`

>_File Output_
>* **COMdmm** (COM object) the serialport object which is written and read from to communicate with the DMM