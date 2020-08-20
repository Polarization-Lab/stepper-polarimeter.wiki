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
