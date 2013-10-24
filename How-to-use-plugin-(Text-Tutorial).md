Open the image to be analyzed in ImageJ. In general plugin works in two modes: 
* particles detection (whole image or ROI)
* particles detection and colocalization analysis (whole image or ROI).

For colocalization you need an image containing two color channels. Plugin auto-detects the number of channels and if it is equal to two then the plugin will automatically switch to second mode (see below).

Launch the detection by choosing Plugins->ComDet->Detect Particles.
![open plugin](http://katpyxa.info/software/ComDet/ComDet_open.png)

## Simple detection

If the image is not two channels image, the following dialog window will appear:
![detection only](http://katpyxa.info/software/ComDet/ComDet_detection_only.png)

Specify estimated particles size and sensitivity and press OK.
To have nice detection usually you need to play with parameters and see how it goes.
After pressing OK plugin runs and puts circle in overlay on top of detected particles.

![before and after detection](http://katpyxa.info/software/ComDet/ComDet_detection_before_after.png)

Also it will provide you 'Results' table containing particles' coordinates and 'Summary' table.
I recommend to play with parameters to get a nice detection result.

## Detection in ROI

If you want detection to be performed in some specific region instead of whole image, select some ROI using any ImageJ ROI selection tools before launching plugin:

![ROI before](http://katpyxa.info/software/ComDet/ComDet_ROI_before.png)

In this case only particles in that ROI will be detected:

![ROI after](http://katpyxa.info/software/ComDet/ComDet_ROI_after.png)

## Detection and colocalization in 2 channels

If your image contains two channels then after pressing 'Detect Particles' the dialog will look a bit more complex:

![detect and colocalize](http://katpyxa.info/software/ComDet/ComDet_detection_and_coloc.png)

In this case you can specify the same parameters of detection for each channel separately.
To get colocalization analysis you need to check "Calculate colocalization?" box. If you uncheck it then only detection will be performed. There is an additional parameter in case of colocalization: maximum distance between spots' centers. It defines at what distance (in pixels) two particles in different channels are considered to be localized. After detection is finished ComDet marks detected particles with circles of their out channel colour and colocalized particles in yellow:

![colocalization mark](http://katpyxa.info/software/ComDet/ComDet_detection_and_coloc_mark.png)

And again, it will give 'Results' and 'Summary' tables. Now the last one contains colocalization information (percentage, etc).
Also 'only ROI detection' mode (as described above) works in this case.

Questions? 

E-mail: katpyxa gmail com