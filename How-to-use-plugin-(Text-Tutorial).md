Open the image to be analyzed in ImageJ. In general plugin works in two modes: 
* particles detection (whole image or ROI)
* particles detection and colocalization analysis (whole image or ROI).

For **colocalization** you need an image containing **two color channels**. Plugin auto-detects the number of channels and if it is equal to two then the plugin will automatically switch to second mode (see below).

Plugin works with time/z-stacks.  

Launch the detection by choosing _Plugins->ComDet->Detect Particles_.
![open plugin](http://katpyxa.info/software/ComDet/ComDet_open.png)

## Simple detection

If the image is not two channels image, the following dialog window will appear:
![detection only](http://katpyxa.info/software/ComDet/ComDet_detection_only_v0.4.0.png)

Specify estimated particles size and intensity threshold (particle brightness) and press OK.
To have good detection usually you need to play with parameters and see how it goes. Checkbox "_Preview..._" allows to see detection on the current picture and simplifies this task.

![gif to show preview interface](http://katpyxa.info/software/ComDet/ComDet_preview_button.gif)
 

By default plugin looks only for particles of specified size. If you check "_Include larger particles?_" box, it will also try to quantify bigger spots.  

If "_Segment larger particles (slow)?_" box is checked, plugin will try to further split large particles into a smaller dots, if it is possible. As its name suggests, this procedure requires computational power and can be slow, especially on big images.

If you choose "_Add to ROI Manager_" option ("All particles"), plugin will add detected rectangular ROIs around particles to [ROI Manager](https://imagej.nih.gov/ij/docs/guide/146-30.html#sub:ROI-Manager...). ROIs will have names in the format of d(detection# in Results table)_ch(#channel)_sl(#slice)_fr(#frame)_c(0 if particle is not colocalized and 1 if it is, see below).

After pressing OK plugin runs and add rectangles in overlay on top of detected particles.

![before and after detection](http://katpyxa.info/software/ComDet/ComDet_detection_before_after_v2.png)

Also it will provide you 'Results' table containing particles' coordinates (see below) and 'Summary' table.
I recommend to play with parameters to get a nice detection result.

## Detection in ROI

If you want detection to be performed in some specific region instead of whole image, select some ROI using any ImageJ ROI selection tools before launching plugin:

![ROI before](http://katpyxa.info/software/ComDet/ComDet_ROI_before_v2.png)

In this case only particles in that ROI will be detected (also supported in "_Preview.._" mode):

![ROI after](http://katpyxa.info/software/ComDet/ComDet_ROI_after_v2.png)

## Detection and colocalization in 2 channels

If your image contains two channels then after pressing 'Detect Particles' the dialog will look a bit more complex:

![detect and colocalize](http://katpyxa.info/software/ComDet/ComDet_detection_and_coloc_v0.4.0.png)

In this case you can specify the same parameters of detection for each channel separately.
To get colocalization analysis you need to check "_Calculate colocalization?_" box. If you uncheck it, then only detection will be performed. 

There is an additional parameter in case of colocalization: maximum distance between spots' centers. It defines at what maximum distance (in pixels) two spots in different channels are considered to be localized.  

**So colocalization is based on the distance between spots' centers!**

Take a notice that "_Preview_..." button in this case will only show detection, it will not mark/analyze colocalization.

After detection is finished ComDet marks detected particles with rectangles of their own channel colour and colocalized particles in yellow:

![colocalization mark](http://katpyxa.info/software/ComDet/ComDet_detection_and_coloc_mark_v2.png)

Also "_Add to ROI Manager_" option is available. ROIs will have names in the format of d(detection# in Results table)_ch(#channel)_sl(#slice)_fr(#frame)_c(0 if particle is not colocalized and 1 if it is). You can add all detected particles or only those that colocalize.

## Results table
Here is example of '_Results_' table ('_Summary_' table is kind of self-explanatory). 

![Results table](http://katpyxa.info/software/ComDet/Results_v.0.4.0.png)  


Columns are: 
1. _Abs_frame_ = absolute frame number in stack (unique frame number)
2. _X_(px)_ = _x_ coordinate of spot (centroid fitting)
3. _Y_(px)_ = _y_ coordinate of spot (centroid fitting)
4. _Channel_ = corresponding channel number
5. _Slice_ = corresponding slice number (if z-stack)
6. _Frame_ = corresponding frame number (if timelapse)
7. _xMin_, _yMin_, _xMax_, _yMax_ = coordinate of rectangle around spot (in pixels)
8. _NArea_ = [the thresholded area](https://github.com/ekatrukha/ComDet/wiki/How-does-detection-work%3F) of the spot in pixels
9. _Colocalized_ = 0 if spot does not colocalize with another and 1 if it does.
10. _ColocIndex_ = corresponds to the detection index in Results table, corresponding to the particle in another channel (if colocalized).
11. _IntegrIntChX_ = for each channel (marked by X number) shows spot's integrated intensity: the sum of all pixels intensity inside [the thresholded area](https://github.com/ekatrukha/ComDet/wiki/How-does-detection-work%3F) minus average spot-specific backgrounds. Background value is calculates as average intensity of pixels on perimeter of the rectangle.
