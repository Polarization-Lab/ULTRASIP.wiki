### Setup
The ULTRASIP instrument consists of a ThorLabs ELL14 rotation stage with a linear polarizer in front of a Hamamatsu ImagEM camera.  By measuring the intensity of an image with the polarizer at positions 0 degrees, 45 degrees, 90 degrees, and 135 degrees, we can compute the Stokes parameters of the incident light.

To start the instrument, plug in the rotation stage and turn on the camera box located on the computer cart next to the computer tower.  It will take a few seconds or so for the ELL14 to initialize.  After both the camera and the motor are on, open MATLAB, ignore the message asking if you want it to make changes to your computer, and navigate to the file path: C:\ULTRASIP\Code\Taking_Data!!!.

### Initialization
Before taking any measurements, MATLAB has to connect to the instrument's rotation stage and camera as well as define certain variables such as the rotation stage's home position, how many frames to capture to trigger the camera, etc.  To initialize the instrument, run `initializeUV.m`.  This script connects to both components by creating objects and sets specific instrument parameters.

Note that the instrument has to be re-initialized every time the MATLAB workspace is cleared.  Unless the user enters any such command in the command window, the instrument will need to be re-initialized after running `ULTRASIP_Auto_Analysis.m` and `ULTRASIP_Read_Data.m`.

### Taking Data
After initializing the instrument, data can be collected by running `UVsamplerun_automated.m`,  `UV_integratingsphere_automated.m`, or `TestIntegratingSphere.m`.  All scripts will save the data collected as a HDF5 file type.  For the integrating sphere project, use `TestIntegratingSphere.m` which collects, saves, processes, and displays all desired data.

### Rotating the polarizer
To manually change the angular position of the polarizer, use the function `Move_motor.m`.  This function takes in the desired angular position relative to the set home position and the motor controller object and moves the motor to that location while also outputting its true position.  The function can read both positive and negative angles.

### Data Processing
Due to polishing marks on the camera sensor, narrowband images will appear to have tiger stripes running from the top left of the image to the bottom right.  These streaks can be corrected and processed by running either the function `IntegratingSphere_Correction.m` or by running the script `ULTRASIP_Auto_Analysis.m`. 

`IntegratingSphere_Correction.m` can handle either workspace variable or file inputs by specifying “pic” or “file” respectively.  It was designed for Stoke’s imaging and will process four images at a time designated by the user.