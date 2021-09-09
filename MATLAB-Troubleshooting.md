### Intermediate images are too dim

There are two possible solutions to this problem:

* Run `ExposureTest.m` to determine the optimum exposure time.

* Adjust source brightness by bringing the source closer to the camera or increasing power.

### Intermediate images are over exposed

Images are considered over-exposed when any one pixel has a value of 65535 counts (max bit depth of the camera)

* Run `ExposureTest.m` to determine the optimum exposure time.

* Adjust source brightness by moving the source away from the camera or decreasing power.

* If all else fails, adding a neutral density filter to the instrument will reduce the amount of light in the system which should help prevent over exposed images.

### ELL14 is not aligned properly

Place a polarizer in front of the source, level with what you want to be considered zero and run either `Calibrate.m` or `AlignUV.m`.  Both scripts output the correct offset for the ELL14 motor.  When the script finishes running, change the "home" variable to the position given by the script and run `ELL14Connect(comPort, home)`.  Use copy and paste to avoid errors.

Example of misaligned (left) versus aligned (right) using `Calibrate.m`:
<p align="center">
<img src="https://github.com/Polarization-Lab/ULTRASIP/blob/main/wiki_images/Calibrate%20example.PNG" width=500> <img src="https://github.com/Polarization-Lab/ULTRASIP/blob/main/wiki_images/Calibrate%20Example%20Aligned.PNG" width=500>

### Image capture takes a significant amount of time

The camera object must be started before it can take a measurement.  When capturing an image with `UV_Data.m`, the camera, if it is not already started, will start itself, take an image, and then stop itself.  The start function takes a significant amount of time to complete, more than the actual image capture in most cases.

For applications where the camera settings do not change, it is wisest to manually start the camera at the beginning of the script using `start(vid)` so that the image capture function can skip the start and stop phase of taking data.  To stop the camera, use the command `stop(vid)` when done taking data.

Keep in mind that the camera object settings cannot be changed once started.  This shouldn’t be a problem for most applications unless running the script `ExposureTest.m` or any other script where the camera settings are modified in any way.

### MATLAB says it can’t access the same port/object that it is already accessing

Usually this error appears when re-initializing and is because the instrument motor or camera wasn’t cleared.  The most efficient way to fix this error is to just restart MATLAB and re-initialize.  