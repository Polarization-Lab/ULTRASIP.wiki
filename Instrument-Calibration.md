### Aligning the Polarizer in the ELL14

The polarizer in the ELL14 is not guaranteed to be perfected level with our definition of zero degrees.  As a result, an offset must be added to the ELL14 motor.  However, due to the nature of the problem, alignment has to be done in a laboratory setting with a source of linearly polarized light aligned with the desired reference zero.  `AlignUV.m` and `Calibrate.m` then find the angular offset needed to properly align the ELL14.  They each use a different method:

* `AlignUV.m` takes n number of stokes images, processes said images, calculates the AoLP of the 100% linearly polarized incident light, and finds the mean.  By knowing the AoLP, the code then knows how far off the reference home is for the ELL14 and adjusts by that amount.  Best practice is to perform more than five measurements, totaling 20 images and five AoLP calculations.  Note that this code changes the home position of the ELL14 automatically.

* `Calibrate.m` is a recursive algorithm that takes images at varying degrees with a step of delD from D_min to D_max.  It then finds the maximum of that dataset and then repeats with a new D_min = max - delD, D_max = max + delD, and delD = delD / 10 until delD is below the angular resolution of the ELL14.  Best practice is to scan from -90 to 90 degrees with an initial delD of 10 degrees.  For visual inspection, the code also plots the camera counts versus ELL14 angle relative to the current reference, see below:
<p align="center">
<img src="https://github.com/Polarization-Lab/ULTRASIP/blob/main/wiki_images/Calibrate%20example.PNG" width=700>

### Setting Exposure Time

The ImagEM13 camera does not automatically set the proper exposure time for images and therefore has to be set manually.  For the time being, this is done in a laboratory environment with 100% linearly polarized light.  `ExposureTime.m` takes images with varying exposure times with the ELL14 at 0 degrees, averages over the whole FOV and plots the average counts versus exposure time.  In addition, the script repeats this process with the ELL14 rotated 90 degrees.  One thing to note is that the data at 90 degrees should be perfectly linear with a shallow slope compared to the data for 0 degrees if the ELL14 is properly aligned.

Also note that the curve will take a different shape depending on the specular distribution of the source.  A narrowband source (top) versus a broadband source (bottom):
<p align="center">
<img src="https://github.com/Polarization-Lab/ULTRASIP/blob/main/wiki_images/ExposureTest%20Narrowband%20Source.PNG" width=400>

<p align="center">
<img src="https://github.com/Polarization-Lab/ULTRASIP/blob/main/wiki_images/ExposureTest%20Broadband%20Source.PNG" width=400>

To ensure quality data, the average counts when the polarizers are parallel and crossed must be in the linear region of the appropriate graph.

Since the exposure is constantly changing in this script, the camera is started and stopped every time data is taken, meaning this process is quite lengthy.  In the future, this process will be streamlined and modified to work in sunlight and non-uniform sources.