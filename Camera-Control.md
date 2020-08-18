# Camera Control

This software interfaces with the Hamamatsu ORCA-Flash4.0LT detector using Matlab's image acquisition toolbox. Note that if using R2020a or later, separate adapter software. At time of this version, this adapter is not functional so R2020 and beyond are not supported. Until this is resolved by Hamamamatsu, use R2019b.

## initializeCamera
**vid = InitializeCamera(mode, ROI, frames)**
> _Summary_
>This function initializes communication with the Hamamatsu ORCA-Flash4.0LT detector using Matlab's image acquisition toolbox.

>_Input_
>* **mode** (int) this determines how many pixels will be binned over to form the image. Options are 1 (no spatial bining), 2 (2x2 bins), and 4 (4x4 bins)
>* **ROI** (list) the ROI to be acquired, in the form [x start, y start, width, height]. The maximum is 2048 x 2048 for no binning. Note that if the mode given is 2 or 4 the amount of possible sampling is reduced. 
>* **frames** (list) (int) the number of frames to be taken in each exposure

>_Output_
>* **vid** (object) - a Matlab image acquisition toolbox class object which can be opened for preview or image acquisition

## Comand Window Prompts
Find below some simple command-window prompts for the

### Preview live feed
This will open an additional window with a live feed from the camera
```
preview(vid)
```

>* **vid** (object) - a Matlab image acquisition toolbox class object which can be opened for preview or image acquisition

### Change frames per trigger
This will change the number of frames captured each time the camera is triggered. Default is set to 1
```
triggerconfig(vid, 'immediate');
vid.FramesPerTrigger = frames;
```

>* **vid** (object) - a Matlab image acquisition toolbox class object which can be opened for preview or image acquisition
>* **frames** (int) - number of frames to acquire each time camera is triggered

### Change exposure
This will change the exposure time of each frame
```
src = getselectedsource(vid);;
src.ExposureTimeControl = 'normal';
src.ExposureTime = exposure;
```

>* **vid** (object) - a Matlab image acquisition toolbox class object which can be opened for preview or image acquisition
>* **exposure** (double) - exposure time in seconds

### Change ROI
change the ROI for image aquisition
```
vid.ROIPosition = ROIPosition;

```

>* **vid** (object) - a Matlab image acquisition toolbox class object which can be opened for preview or image acquisition
>* **ROIPosition** (array) - an array of the format [x start, y start, width, height]. The maximum is 2048 x 2048 for no binning. Note that if the binning mode is 2 or 4 the amount of possible sampling is reduced by that factor. 

### Take image
take an image with the existing settings

```
start(vid)
im = getdata(vid);
stop(vid)
```

>* **vid** (object) - a Matlab image acquisition toolbox class object which can be opened for preview or image acquisition
>* **im** (image) - image data