### Intermediate images are too dim

There are two possible solutions to this problem:

* Run `FindExposure.m` to determine the optimum exposure time.

* Adjust source brightness by bringing the source closer to the camera or increasing power.

### Intermediate images are over exposed

Images are considered over-exposed when any one pixel has a value of 65535 counts (max bit depth of the camera)

* Run `ExposureTest.m` to determine the optimum exposure time.

* Adjust source brightness by moving the source away from the camera or decreasing power.

* If all else fails, adding a neutral density filter to the instrument will reduce the amount of light in the system which should help prevent over exposed images.

### MATLAB says it can’t access the same port/object that it is already accessing

Usually this error appears when re-initializing and is because the instrument motor or camera wasn’t cleared.  The most efficient way to fix this error is to just restart MATLAB and re-initialize.

### Property value can not be set below the minimum value constraint. See PROPINFO(OBJ,'PROPERTY').)

The MATLAB drivers for the Hamamatsu camera are outdated and don't get much maintenance, this is one of the problems that has yet to be fixed by the developer.  Just note that the exposure time "minimum value" can float around so try restarting MATLAB a few times.  Best practice is to try not to close the program (if possible) once the exposure time constraint can be set to the desired minimum.

### Error using imaqdevice/triggerconfig: Trigger configurations are read-only while Running is on.

This error most likely came up when starting the camera object.  This error indicates that the camera object has already been started so, to fix this error, simply run the command `stop(vid)`.  It is common to get this error when writing scripts where the camera object is started since there may be other errors in the script that stop it from reaching the `stop(vid)` command that may or may not be at the end of the script.  Good practice is to put a `stop(vid)` at the start of the script, before the camera object is started.