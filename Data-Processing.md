### Lab Setting Assumptions

If the setup meets the criteria in “Instrument Calibration”, then the following can be done:
* Each image can be represented by a single value equal to the average of the image over the entire field of view.  This applies to both raw images and processed data.
* The DoLP in this setting will be 100%
* The AoLP in this setting will be equal to the offset of the ELL14 polarizer from the reference polarizer

### Polishing Marks

The ImagEM13 camera sensor has polishing marks that interfere with image quality for narrowband sources.  To circumvent this issue, the variance of these marks in the frequency domain is minimized.  Running this correction also reduces the image array size from 512x512 to 323x275.  Before and after correction example: 

<Put images here>

### Stokes Parameters Calculation

From the corrected intermediate images, the first three Stoke’s Parameters can be found by the following (note S0 can be found using two methods):
* S0 = img0 + img90 = img45 + img135
* S1 = img0 - img90
* S2 = img45 - img135

These calculations are done for every pixel, yielding three Stokes images:

<p align="center">
<img src="https://github.com/Polarization-Lab/ULTRASIP/blob/main/wiki_images/Stokes%201.jpg" width=500>

ULTRASIP is not able to measure the flux of circular polarization so S3 remains unknown. However, sometimes analyzing the Stokes parameters is more intuitive when these parameters are normalized:
* s0 = 1
* s1 = (img0 - img90) / (img0 + img90)
* s2 = (img45 - img135) / (img45 + img135)

### AoLP and DoLP Calculation

The normalized Stokes parameters are then used to calculate the angle of linear polarization (AoLP) and the degree of linear polarization (DoLP) which are given by the following:
* AoLP = 1/2 arctan2(s2 / s1)
* DoLP = sqrt(s1^2 + s2^2)

Again, these only apply for the linear polarized flux since ULTRASIP cannot measure the flux of circularly polarized light.  Example of AoLP and DoLP images:

<insert image here>

### Example: DoLP and AoLP versus reference angle plots, S2 vs S1 plot

Assuming lab conditions, every pixel will have the same (or similar) value, meaning every image taken in these conditions can be treated as a point on a graph.  To account for noise, the point is found by taking the average over the entire field of view of the image.  AoLP and DoLP plots:
<p align="center">
<img src="https://github.com/Polarization-Lab/ULTRASIP/blob/main/wiki_images/DOLP%20AOLP%20Plot%20100p.PNG" width=1000>

Sometimes, it may be more useful to look at data by plotting S2 vs S1.  Example S2 vs S1 plot:

<ofijweiofjeo>
