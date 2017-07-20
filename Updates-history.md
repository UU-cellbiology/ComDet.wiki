## 0.3.6.1
- added integrated intensity for the case of detection in one channel and quantification in another.

## 0.3.6
- shapes of ROIs changed from circular to rectangular;
- added possibility to include spots that are larger than specified size;
- added integrated intensity quantification (minus BG) and ratio for 2-channel image;
- for 2-channel image added 2 extra modes, when detection happens in only one channel and then another channel is quantified;
- fixed field names to allow scripting;

## 0.3.5
- image thresholding improved for non-gaussian noise (confocal-like); if histogram is "peaked", the peak is removed;
- particle area threshold is increased giving more particles;
- fixed "Sort Results" function;

## 0.3.4
- image thresholding/particle detection improved;
- now gives error message if using "Sort Results" with empty Results table;

## 0.3.3
- first public release;
- added variable detection levels (SNR=3,4,5,10,20,30)
- added calculation of colocalization for two-channels images;