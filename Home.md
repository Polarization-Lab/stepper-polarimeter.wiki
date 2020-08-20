# Welcome to the stepper-polarimeter wiki!
![](https://github.com/kira-hart/stepper-polarimeter/blob/master/wiki_images/Full_Logo3gray.png)
<br/>
This document describes Matlab software written for the control of the "Stepper Polarimeter" located in Meinel 767. It is based on the original instrument software designed by Brian Daughtey and adapted by Lisa Li. Matlab software adapted by Kira Hart. This document is broken into 5 sections

1. Instrument Components and Design  <br/>
2.[Instrument Control](https://github.com/kira-hart/stepper-polarimeter/wiki/Instrument-Control-Software)<br/>
3. File Structure and I/O<br/>
4. Calibration<br/>
5. Polarimetric Data Analysis<br/>

## Instrument Overview
The stepper is a Mueller Matrix imaging polarimeter. To reconstruct the Mueller matrix of a sample the Stepper Polarimeter measures a sequence of 64 images at varying polarization state generator (PSG) and polarization state analyzer (PSA) configurations. These 64 measurements set up a system of linear equations that relate the measured flux to the Mueller matrix elements. This linear system is called the polarimetric measurement equation. 

The instrument is comprised of

* Collimating lens
* Beam splitter
* Reference detector
* Glan-Thompson horizontal linear polarizer (LP)
* POSS true zero-order linear retarder (LR) on a motorized rotation mount
* Sample stage
* POSS true zero-order LR on a motorized rotation mount
* Wire-grid LP
* 16-bit CMOS camera

(2) and (3) form the Polarization State Generator (PSG); (5) and (6) form the Polarization State Analyzer (PSA)

### Removable Retarders
The Stepper Polarimeter has a pair of visible spectrum retarders and near infrared spectrum retarders. “VIS” is written on the visible pair while “NIR” is written on the near infrared pair. The generator and analyzer of each set are labeled. The wave-plates are polyoctahedral silsesquioxanes (POSS) true zero-order quartz retarders. The retarder case is usually kept on the shelf above the Stepper Polarimeter Camera.

The generator retarder (“GEN”) should be attached to the motor closer to the monochromator source. The analyzer retarder (“ANA”) should be attached to the motor closer to the camera.  When attaching the retarders, make sure the tick marks on the retarder mounts line up with the tick marks on the motor mounts when looking at the retarder face-on.

### Monochromator
Turn on the monochromator located to the right of the tent. It is the large, teal-colored box. The power switch is the green button on the front of the box. Let the monochromator warm up and stabilize for 5 minutes.  Verify the Stepper is aligned properly (often meaning: check to see if the beam is collimated).   Mount the sample in either transmission or reflection. 

### Filters and Intensity Regulation
To ensure proper calculations in the Mueller Matrix, the images taken by the Stepper cannot be saturated. Saturation occurs when the maximum number on the image intensity scale is above 65,536.  The maximum intensity will change as the Stepper retarders iterate through different polarization states. 

Ways to control intensity: 
    *Add ND filters in the cage plate before the Glan Thompson polarizer. (The usual method.)
    *Electronic shutter Speed (ES) changes exposure time.  Set the “Exposure time setting” to “Electronic Shutter”. Set the desired electronic shutter setting (0.03s – 10s). 
