# Instrument Components and Design

The instrument is comprised of

* Collimating lens
* Beam splitter 
* [Reference detector](https://www.digikey.com/en/product-highlight/t/texas-instruments/opt101-photodiodes-and-transimpedance-amplifier)
* Glan-Thompson horizontal [linear polarizer (LP)](https://moxtek.com/optics-product/broadband-polarizer/)
* POSS true zero-order [linear retarder (LR) ](https://www.meadowlark.com/precision-achromatic-retarder-p-91?mid=4) on a motorized rotation mount
* [Sample stage](https://www.newport.com/p/423)
* POSS true zero-order LR on a [motorized rotation mount](https://www.newport.com/p/PR50PP)
* [Wire-grid LP](https://moxtek.com/optics-product/visible-polarizers-optical-polarizers/l)
* [16-bit CMOS camera](https://www.hamamatsu.com/jp/en/product/type/C11440-42U30/index.html)

(2) and (3) form the Polarization State Generator (PSG); (5) and (6) form the Polarization State Analyzer (PSA)

![](https://github.com/Polarization-Lab/stepper-polarimeter/blob/master/wiki_images/Stepper.jpg)
Image of the Stepper Polarimeter 

### Removable Retarders
The Stepper Polarimeter has a pair of visible spectrum retarders and near infrared spectrum retarders. “VIS” is written on the visible pair while “NIR” is written on the near infrared pair. The generator and analyzer of each set are labeled. The wave-plates are polyoctahedral silsesquioxanes (POSS) true zero-order quartz retarders. The retarder case is usually kept on the shelf above the Stepper Polarimeter Camera.

The generator retarder (“GEN”) should be attached to the motor closer to the monochromator source. The analyzer retarder (“ANA”) should be attached to the motor closer to the camera.  When attaching the retarders, make sure the tick marks on the retarder mounts line up with the tick marks on the motor mounts when looking at the retarder face-on.

### Monochromator
Turn on the [monochromator](https://www.axometrics.com/products/light-sources/tvs-2) located to the right of the tent. It is the large, teal-colored box. The power switch is the green button on the front of the box. Let the monochromator warm up and stabilize for 5 minutes.  Verify the Stepper is aligned properly (often meaning: check to see if the beam is collimated).   Mount the sample in either transmission or reflection. 

### Filters and Intensity Regulation
To ensure proper calculations in the Mueller Matrix, the images taken by the Stepper cannot be saturated. Saturation occurs when the maximum number on the image intensity scale is above 65,536.  The maximum intensity will change as the Stepper retarders iterate through different polarization states. 

Ways to control intensity: 
    *Add ND filters in the cage plate before the Glan Thompson polarizer. (The usual method.)
    *Electronic shutter Speed (ES) changes exposure time.  Set the “Exposure time setting” to “Electronic Shutter”. Set the desired electronic shutter setting (0.03s – 10s). 
