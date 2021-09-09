### Polishing Marks

The ImagEM13 camera sensor has polishing marks that interfere with image quality for narrowband sources.  To circumvent this issue, the variance of these marks in the frequency domain is minimized.  Before and after correction example: 

<Put something here>

### Stokes Parameters Calculation

From the corrected intermediate images, the first three Stoke’s Parameters can be found by the following (note S0 can be found using two methods):
* S0 = img0 + img90 = img45 + img135
* S1 = img0 - img90
* S2 = img45 - img135

These calculations are done for every pixel, yielding three Stokes images:

<p align="center">
<img src="https://github.com/Polarization-Lab/ULTRASIP/blob/main/wiki_images/Stokes1.JPG" width=500>

ULTRASIP is not able to measure the flux of circular polarization so S3 remains unknown. However, sometimes analyzing the Stokes parameters is more intuitive when these parameters are normalized:
* s0 = 1
* s1 = (img0 - img90) / (img0 + img90)
* s2 = (img45 - img135) / (img45 + img135)



### AoLP and DoLP Calculation

<>