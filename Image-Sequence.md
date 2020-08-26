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
>* **fn** (str) the name of the .h5 file including the file path. An example is  `'c:/Stepper Data/My Folder/measurement_name-date.h5'`
>* **wavelength** (double) the wavelength in nm
>* **exposure** (double) the exposure time, should be between 0.03 and 10 seconds
>* **vid** (video) the initialized vid object
>* **num_meas** (int) the number of measurements in the measurement sequence, usual setting for the stepper is 64
>* **COMmono** (COM object) the serialport object which is written and read from to communicate with the monochromator
>* **COMdmm** (COM object) the serialport object which is written and read from to communicate with the DMM
>* **xps** (xps) the initialized xps instance 
>* **framesPerTrigger** (int) the number of frames which will be averaged over

>_File Output_
This function creates a group `'/images/wave###'` associated with the input `fn`. All subsequent data sets and attributes are saved under this group
>* **/darkdata** (dataset) dark field image
>* **/darkref** (dataset) dark field reference data
>* **/meas#/imagedata** (dataset) a group is made for each measurement in the sequence. If there are 64 measurements total,there will be 64 groups. Image data will be a data set with dimensions [ ROI ROI framesPerTrigger].
>* **/meas#/refdata** (dataset) a group is made for each measurement in the sequence. If there are 64 measurements total,there will be 64 groups. This stores the voltage measurements associated with each measurement
>* **/exposure_time** (attr) 
>* **/frames_per_trigger** (attr) 
>* **/image_dimension** (attr) 
 ## Example Script to Conduct Measurement

The below script  contains all of the pieces necessary to run a measurement (make sure `initialize.m` is run first). This example conducts measurements at 3 wavelengths: 575, 600, and 624 nm.

```
%create HDF5 dataset

%where file will be saved
fp = 'c:/Stepper Polarimeter/Stepper Software Rebuild/TestData/Dichroic/';

%meta data to be saved
date = date();
starttime = datestr(now);

%user notes about the measurement 
usernotes = 'taken by khart ; dichroic at 0 degrees, wavelengths near cut off';

%the name of the h5 file 
fn = 'dichroic0';
name = strcat(fp,fn,'-',date,'.h5');

num_meas = 64;

%measurement sequence for wavelength 1
wavelength=575;
exposure = 0.17;
framesPerTrigger = 3;
homeMotor(xps)
wavelengthSweep(name,wavelength,exposure ,vid,num_meas, COMmono,COMdmm, xps, framesPerTrigger)

%measurement sequence for wavelength 2
wavelength=600;
exposure = 0.17;
framesPerTrigger = 3;
homeMotor(xps)
wavelengthSweep(name,wavelength,exposure ,vid,num_meas, COMmono,COMdmm, xps, framesPerTrigger)

%measurement sequence for wavelength 3
wavelength=625;
exposure = 0.17;
framesPerTrigger = 3;
homeMotor(xps)
wavelengthSweep(name,wavelength,exposure ,vid,num_meas, COMmono,COMdmm, xps, framesPerTrigger)



endtime = datestr(now);

[PSA, PSG] = generate_PSAG_angles(num_meas);

%write attibutes to directory
 h5writeatt(name,'/images/','start_time', starttime);
 h5writeatt(name,'/images/','end_time', endtime);
 h5writeatt(name,'/images/','user_notes', usernotes);
 h5writeatt(name,'/images/','PSG_positions', PSG); 
 h5writeatt(name,'/images/','PSA_positions', PSA); 

% close ports 
fclose('all');
close all
clc
instrreset


```