### The camera is making a really annoying high pitched sound

Turn the camera off immediately and let it sit for a bit, this sound means it is overheating.  This also means that the fan was not enabled and needs to manually be enabled in MATLAB.  There should be code to do this in `initializeUV.m` but if not, add the following:

`PUT CODE HERE`

It is also recommended to use if statements to check if the camera fan is on before every image acquisition:

`PUT CODE HERE`

### I think my light source is flickering

Run `Record.m`.  This script plots the average camera counts versus the elapsed time.  A temporally consistent source will have a relatively flat plot.  It may fluctuate between +/- 2000 counts due to the inherent noise of the camera.

Try changing the batteries or the bulb, if neither work, try a different source.