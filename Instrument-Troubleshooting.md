### The camera is making a really annoying high pitched sound

Turn the camera off immediately and let it sit for a bit, this sound means it is overheating.  This also means that the fan was not enabled and needs to manually be enabled in MATLAB.  There should be code to do this in `initializeUV.m` but if not, add the following:

`src.SensorCoolingFan = ‘on’`

It is also recommended to use if statements to check if the camera fan is on before every image acquisition:

`if src.SensorCoolingFan ~= ’on’`

`     src.SensorCoolingFan = ‘on’`

`end`

If the fan was on the entire time given by the fan indicator on the camera, then the solution is beyond this wiki for the time being.

### I think my light source is flickering

Run `Record.m`.  This script plots the average camera counts versus the elapsed time.  A temporally consistent source will have a relatively flat plot.  It may fluctuate between +/- 2000 counts due to the inherent noise of the camera.

Try changing the batteries or the bulb, if neither work, try a different source.

### DoLP is not (or not close enough to) 100% when it should be

There are many problems to consider when the DoLP is lower than expected.  However these are the most common:

* One possibility is that the diattenuation of the polarizer used in the instrument isn’t high enough.  This issue can be somewhat mitigated by stacking polarizers or replacing said polarizer with a better one.

* Another possibility is that stray light with unknown polarization might be getting into the system.  Covering the pupil of the camera with a blackout curtain usually eliminates this problem.

Retake the measurement and see if the same DoLP appears.  If not, then: 

* The light source could be temporally non uniform.  If this is a problem, run `Record.m` to investigate further.

* The ELL14 motor could have gotten stuck on something and didn’t get to the position it needed to get to.  This issue is usually very obvious given the sound it makes.

Finally, the ELL14 motor and the camera may be moving and taking a picture at the same time, resulting in unreliable flux images.  At the time of writing this (8/20/2020), it is unclear if this issue is even an issue and more research is necessary to determine if this is a valid problem.  But if all else fails, make MATLAB pause for one to two seconds between calling `Move_motor.m` and `UV_Data.m`.  Although it is unclear if this is what is causing the error, putting a pause has shown significant improvement in data quality.