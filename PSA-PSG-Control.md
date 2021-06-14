# PSA/PSG Control

This software interfaces Newport XPS motion controller. 

## initializeMotor
**xps = InitializeMotor()**
> _Summary_
>This script initializes the XPS and homes the motors to absolute zero. Internal to this function are the IP address and connection parameters which should not be changed. If persistent errors occur, the computer may need to be restarted. The error log for the motor can be checked by going to 128.196.206.38 in a web browser.

>_Input_
>* none

>_Output_
>* **xps** (XPS object) the initialized XPS instance

## homeMotor
**[ ] = homeMotor(xps)**
> _Summary_
>This function homes the motors to their absolute zero position. This function is more precise than the ```movePSA()```  or ```movePSG()``` functions and eliminates drift. Use this function when changing wavelengths and restarting the PSA/PSG measurement sequence.

>_Input_
>* **xps** (XPS object) the initialized XPS instance

>_Output_
>* none

## movePSG
**[ ] = movePSG(xps,newPos)**
> _Summary_
>This function changes the position of the PSG with respect to its absolute zero position

>_Input_
>* **xps** (XPS object) the initialized XPS instance
>* **newPos** (double) is the new position in units of degrees

>_Output_
>* none

## movePSA
**[ ] = movePSA(xps,newPos)**
> _Summary_
>This function changes the position of the PSA with respect to its absolute zero position

>_Input_
>* **xps** (XPS object) the initialized XPS instance
>* **newPos** (double) is the new position in units of degrees

>_Output_
>* none

## generate_PSAG_angles
**[ PSA, PSG ] = generate_PSAG_angles(xps,numMeas)**
> _Summary_
>This function generates arrays of PSA/PSG angles for a given number of measurements. The default for the Stepper is 64 measurements. The PSA is set to rotate at the optimized rate of 4.91 times that of the PSG

>_Input_
>* **xps** (XPS object) the initialized XPS instance
>* **numMeas** (int) number of measurements in sequence
>_Output_
>* **[PSA,PSG]** (arr) 2 arrays of PSA/PSG angles in degrees

# Trouleshooting
If struggling to connect to the xps motor first check that you are connected to the ethernet and are authenticated on the network. If that doesn't work, you may need to reconfigure the static IP address. The IP address information can be found on 765-Polarizer/Stepper at C://Stepper Polarimeter//IP_information.txt. To make this change follow the steps below:
1. Settings > Network and Internet
2. Click Network Connections
3. Right-click on ethernet and select properties
4. Select IPv4/TCP in the list
5. input and save the information in IT_information.txt

This change may take a few minutes to take effect, wait then retry the initialization 