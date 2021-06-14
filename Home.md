# Welcome to the stepper-polarimeter wiki!
![](https://github.com/kira-hart/stepper-polarimeter/blob/master/wiki_images/Full_Logo3gray.png)
<br/>
This document describes Matlab software written for the control of the "Stepper Polarimeter" located in Meinel 765. It is based on the original instrument control software designed by Brian Daughtey and adapted by Lisa Li. Matlab software adapted by Kira Hart. This document is broken into 5 sections

1. [Instrument Components and Design](https://github.com/kira-hart/stepper-polarimeter/wiki/Instrument-Components-and-Design)  <br/>
2. [Instrument Control](https://github.com/kira-hart/stepper-polarimeter/wiki/Instrument-Control-Software)<br/>
3. File Structure and I/O<br/>
4. [Calibration](https://github.com/Polarization-Lab/stepper-polarimeter/wiki/Calibration)<br/>
5. Polarimetric Data Analysis<br/>

## Instrument Overview
The stepper is a Mueller Matrix imaging polarimeter. To reconstruct the Mueller matrix of a sample the Stepper Polarimeter measures a sequence of 64 images at varying polarization state generator (PSG) and polarization state analyzer (PSA) configurations. These 64 measurements set up a system of linear equations that relate the measured flux to the Mueller matrix elements. This linear system is called the polarimetric measurement equation. 

