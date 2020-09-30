# Reference Detector Control
 Both the reference detector and shutter interface with Matlab through a [NI DAQ USB-6210](https://www.ni.com/en-us/support/model.usb-6210.html). The reference detector is connected to analog input port 17. 

## Example : Command Line Interfaces with the DAQ

# Legacy DMM Control 
Prior to October 2020, the reference detector was communicated with through an interface with a digital multi-meter (DMM). While this code is now legacy it is included below in the event that the DMM is needed for other projects. 
## initializeDMM
**COMdmm = InitializeDMM()**
> _Summary_
>This function initialized the DMM and configures the serial port to match the optimal settings as per the Aligent digital multimeter

>_Input_
>* none

>_Output_
>* **COMdmm** (COM object) the serialport object which is written and read from to communicate with the DMM

## prepare_DMM
**[ ] = prepare_DMM(COMdmm, exposure)**
> _Summary_
>This function prepares the DMM to be triggered. It sets the number of triggers to be output to the external buffer to correspond with the exposure time of the detector and clears any residual error or leftover echo from the internal buffer. 

>_Input_
>* **COMdmm** (COM object) the serialport object which is written and read from to communicate with the DMM
>* **exposure** (double) exposure time of the measurement in seconds, should be set to equal the exposure time of the camera

>_Output_
>* none

## trigger_DMM
**[ ] = prepare_DMM(COMdmm)**
> _Summary_
>this function sends the trigger command reference detector, beginning the measurement. `prepare_DMM` _must_ be executed before this to initialize the DMM. `read_DMM ` is utilized after to retrieve the measurement

>_Input_
>* **COMdmm** (COM object) the serialport object which is written and read from to communicate with the DMM

>_Output_
>* none


## read_DMM
**[num] = read_DMM(COMdmm)**
> _Summary_
>This function returns the measurements from the DMM and must be executed after `trigger_dmm`. This function will transfer the reading from the internal to external buffer, and then convert the returned string into an array of voltages. 

>_Input_
>* **COMdmm** (COM object) the serialport object which is written and read from to communicate with the DMM
>* **exposure** (double) exposure time of the measurement in seconds, should be set to equal the exposure time of the camera

>_Output_
>* **num** (array) and an array of voltages read out from the DMM

## Example Reference Detector Operation
The following is an example of the proper order to execute the DMM function and return an array of measurements
```
exposure =0.5; %set exposure time

prepare_DMM(COMdmm,exposure)
trigger_DMM(COMdmm)
pause(exposure)
reading = read_DMM(COMdmm,exposure)
```

here, `pause` is used to ensure adequate time is given for the entire internal memory to be read out to the external buffer
