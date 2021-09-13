### Intermediate images are too dim

There are two possible solutions to this problem:

* Run `ExposureTest.m` to determine the optimum exposure time.

* Adjust source brightness by bringing the source closer to the camera or increasing power.

### Intermediate images are over exposed

Images are considered over-exposed when any one pixel has a value of 65535 counts (max bit depth of the camera)

* Run `ExposureTest.m` to determine the optimum exposure time.

* Adjust source brightness by moving the source away from the camera or decreasing power.

* If all else fails, adding a neutral density filter to the instrument will reduce the amount of light in the system which should help prevent over exposed images.

### MATLAB says it can’t access the same port/object that it is already accessing

Usually this error appears when re-initializing and is because the instrument motor or camera wasn’t cleared.  The most efficient way to fix this error is to just restart MATLAB and re-initialize.

### Property value can not be set below the minimum value constraint. See PROPINFO(OBJ,'PROPERTY').)