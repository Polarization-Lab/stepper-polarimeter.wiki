# Calibration

## BuildCalData(lambdalist,ROI,fp,fn) 

this function generates the matrix which is fit to during calibration

assigned : kira
uses
load image data (DFC, and averaging)
load ref data (averaging)

1. imports image data, imports the reference data
2. reference correction

return an Nlambda x 64 x ROIx by ROIy matrix

save the caldatamatrix in the master h5 file

## AirCalMeasurement
this is just standararized mk_edit

## CalibrationFit
input:
caldatamatrix
lambdalist
nMeas

output:
amp
delta_psg
theta_psg
delta_psg
theta_psg
theta_lp
rmse

save:
above values into hdf5 file



##

