In short, detection scheme is presented on this picture:

![detechtion scheme](http://katpyxa.info/software/ComDet/Detection.png)  

First, the image is convoluted with Gaussian mexican hat filter with the size provided by user. Gaussian enhances spots of specified size, while "mexican hat" lobes remove inhomogeneous background.

On the second stage we build histogram of convoluted image and fit it with Gaussian to find a threshold. Gaussian fit represents noise background, i.e. majority of pixels at the image. Regular cut-out is 3*SD, but in the plugin detection parameters it can be increased (SNR=3,SNR=4,SNR=5, etc). So the _Intensity threshold_ number is exactly the coefficient before SD.

Convoluted image is thresholded, some speckles are removed with dilution/erosion operations and so leftover spots are used to calculate centroid _x_,_y_ on original image. Also pixels within these spots are used for Integrated Intensity (IntegratedInt) and NArea values calculation.

### How is Integrated Intensity (IntegratedInt) calculated?

Integrated intensity is measured in the following way. First, average intensity over perimeter of bounding rectangle is calculated, it is background intensity, _I<sub>bg</sub>_. Then I calculate sum of intensities of all _N_ pixels inside the thresholded spot area _S<sub>in</sub>_. To get the final value,  

_IntegratedInt_ = _S<sub>in</sub>_ − _I<sub>bg</sub>_ ∗ _N_  

So from each pixel intensity I subtract average background value.

Make a notice that in case of colocalization of particle 1 from channel 1 and particle 2 from channel two, their integrated intensities in the same channel can be different because of different particle sizes.


