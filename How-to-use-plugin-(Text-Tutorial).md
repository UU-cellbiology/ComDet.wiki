Open the image to be analyzed in ImageJ. In general, the plugin works in two modes: 
* particles detection (whole image or ROI)
* particles detection and colocalization analysis (whole image or ROI).

For **colocalization** you need a [color composite image](https://imagej.net/Color_Image_Processing#Color_Composite_Images) containing **multiple color channels (two or more)**. Plugin auto-detects the number of channels and if it is more than one then the plugin will automatically switch to second mode (see below).

The plugin works with time/z-stacks.  

Launch the detection by choosing _Plugins->ComDet->Detect Particles_.
![open plugin](http://katpyxa.info/software/ComDet/ComDet_open_v.0.5.0.png)

## Simple detection

If the image is not a multi-channel image, the following dialog window will appear:
![detection only](http://katpyxa.info/software/ComDet/ComDet_detection_only_v0.5.0.png)

Specify estimated particle size and intensity threshold (particle brightness) and press OK.
To have good detection, usually you need to play with parameters and see how it goes. Checkbox "_Preview..._" allows to see detection on the current picture and simplifies this task.
The "ROI shape" option allows you to choose if you want your detection to be displayed as "Ovals" or "Rectangles". 

![gif to show preview interface](http://katpyxa.info/software/ComDet/ComDet_preview_button.gif)
 

By default plugin looks only for particles of the specified size. If you check "_Include larger particles?_" box, it will also try to quantify bigger spots.  

If "_Segment larger particles (slow)?_" box is checked, the plugin will try to further split large particles into smaller dots, if it is possible. As its name suggests, this procedure requires computational power and can be slow, especially on big images.

If you choose "_Add to ROI Manager_" option ("All particles"), the plugin will add detected ROIs around particles to [ROI Manager](https://imagej.nih.gov/ij/docs/guide/146-30.html#sub:ROI-Manager...). ROIs will have names in the format of ind(detection# index in Results table)_ch(#channel)_sl(#slice)_fr(#frame)).

After pressing OK, the plugin runs and adds ovals/rectangles in overlay on top of detected particles.

![before and after detection](http://katpyxa.info/software/ComDet/ComDet_detection_before_after_v2.png)

Also, it will provide you 'Results' table containing particles' coordinates (see below) and 'Summary' table.
I recommend playing with parameters to get a nice detection result.

## Detection in ROI

If you want detection to be performed in some specific region instead of the whole image, select some ROI using any ImageJ ROI selection tools **before** launching the plugin:

![ROI before](http://katpyxa.info/software/ComDet/ComDet_ROI_before_v2.png)

In this case, only particles in that ROI will be detected (also supported in "_Preview.._" mode):

![ROI after](http://katpyxa.info/software/ComDet/ComDet_ROI_after_v2.png)

## Detection and colocalization in multi-channel image (two or more channels)

If your image contains multiple channels, then after pressing 'Detect Particles', the dialog will look different:

![colocalization dialog](https://github.com/user-attachments/assets/1142cea4-d9d6-492f-a182-f0ff87f4e751)   

First, the plugin will show the window above with the general setup, and later it will proceed with a series of parameter windows, specifying detection parameters for each channel. 
To get colocalization analysis, you need to check "_Calculate colocalization?_" box. If you uncheck it, then only detection will be performed. 

There is an additional parameter in the case of colocalization: maximum distance between spots' centers. It defines the maximum distance (in pixels) between two spots in different channels to be considered as colocalized.  

**So colocalization is based on the distance between spots' centers!**  

One extra option called "_Join ROIs for intensity of colocalized particles_" specifies  
how the integrated intensity of colocalized spots is calculated. If it is selected,  
for spots in 2 channels, a new rectangular ROI joining the original spots ROIs will be built  
and used for quantification. This option is preferred if you quantify, for example,  
proteins on the same vesicle.  
If unselected, original unmodified ROIs from each channel are used. It is more relevant  
for the situation where you quantify two different structures (like pre- and post-synapse, for example).  
See [this thread](https://forum.image.sc/t/comdet-0-5-4-merges-rectangle-of-colocalized-spots-changing-integint-of-particles/113502) for discussion.  
   

After you press "OK", a series of windows for detection parameters for each channel will pop up:

![detect during colocalize](http://katpyxa.info/software/ComDet/ComDet_detection_and_coloc_v0.5.0_multich.png)

Take notice that "_Preview_..." button in this case will only show detection, it will not mark/analyze colocalization.

After detection is finished, ComDet marks detected particles with ovals/rectangles of their own channel (LUT) color and colocalized particles in overlapping color:

![colocalization mark](http://katpyxa.info/software/ComDet/ComDet_detection_and_coloc_mark_v2.png)

Also "_Add to ROI Manager_" option is available. ROIs will have names in the format of ind(detection# index in Results table)_ch(#channel)_sl(#slice)_fr(#frame). You can add all detected particles or only those that colocalize.

_Only ROI detection_ mode (as described above) also automatically works in this case. 

## Results table
Here is an example of '_Results_' table ('_Summary_' table is kind of self-explanatory). 

![Results table](http://katpyxa.info/software/ComDet/Results_v.0.5.0.png)  

The number of entries in this table is always equal to the number of detected
particles in all channels, it is independent of colocalization analysis parameters.  

Columns are: 
1. _Abs_frame_ = absolute frame number in stack/hyperstack (unique frame number)
2. _X__(px) = _x_ coordinate of spot (centroid fitting)
3. _Y__(px) = _y_ coordinate of spot (centroid fitting)
4. _Channel_ = corresponding channel number, where the particle was detected
5. _Slice_ = corresponding slice number (if z-stack)
6. _Frame_ = corresponding frame number (if timelapse)
7. _xMin_, _yMin_, _xMax_, _yMax_ = coordinate of rectangle around spot (in pixels)
8. _NArea_ = [the thresholded area](https://github.com/ekatrukha/ComDet/wiki/How-does-detection-work%3F) of the spot in pixels
9. _IntegrIntChX_ = for each channel (marked by X number) shows the spot's integrated intensity: the sum of all pixels intensity inside [the thresholded area](https://github.com/ekatrukha/ComDet/wiki/How-does-detection-work%3F) minus average spot-specific backgrounds. Background value is calculated as the average intensity of pixels along the perimeter of the rectangle.
Notice that in case of colocalization, this value is calculated using the area/size of the spot obtained in detected channel.

10. _ColocChX_ = equals to 1, if the spot is colocalized in this channel (marked by X number) and 0 otherwise. Notice, that it is always 1 in the channel, where the particle itself is detected (so it kind of colocalizes with itself). Also keep in mind, that if three particles from three different channels are colocalized, there would be three rows in the Results table. But! For three (and more) colors combinations there could be a situation when this value is less. For example, if particle in ch1 colocalized with ch2, ch2 colocalized with ch3, but ch1 and ch3 distance is larger the colocalization distance, so they are not colocalized. The main purpose of these columns is to provide you with information on this situation so you can perform a detailed analysis and extract the required info yourself (by filtering data in Excel or any other program).

11. _ColocIndChX_ = corresponds to the unique detection index (last column) in Results table, corresponding to the particle in another channel (if colocalized). Zero otherwise.
12. _Index_ = unique index for each detection.
