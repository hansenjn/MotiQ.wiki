# Step-by-step guide to find optimal MotiQ thresholder settings
<p align="center">
  <i>This guide was written on Dec 30, 2022, for MotiQ thresholder version v0.1.2 (contained in <a href="https://github.com/hansenjn/MotiQ/releases/tag/v0.1.5">this MotiQ release</a>).</i>
</p>

This guide shows you how to manually find good / better settings for MotiQ thresholder.

1.	Launch FIJI or ImageJ
2.	Open a representative image from your data set to be analyzed.
---

2.	If you are analyzing a 3D image (which would contain multiple “slices”), create a maximum projection by clicking on the menu entry “Image > Stacks > Z Project…” in FIJI, select “Max Intensity” as Projection type (if not already selected), and press OK. Proceed on the following steps with the upcoming “MAX…” image window.
3.	Launch the “Threshold” dialog via the menu entry “Image > Adjust > Threshold…”
4.	Now those regions in the image will be marked red that the selected threshold will pick up as “macrophage pixels”
5.	Open the selection box where “Default” is written and try to find a "good threshold algorithm" (see [Note 1](https://github.com/hansenjn/MotiQ/wiki/Find-MotiQ-Thresholder-Settings/_edit#note-1---what-is-a-good-threshold) below) that detects “macrophage pixels” but not background pixels from the list of available thresholds (e.g., Huang, Triangle, MinError).

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/210097229-290eb981-47ad-4c5d-80c6-d480f6079535.png" width = 200>
</p>

6.	If finding a "good threshold algorithm" (see [Note 1](https://github.com/hansenjn/MotiQ/wiki/Find-MotiQ-Thresholder-Settings/_edit#note-1---what-is-a-good-threshold) below) was not successful, continue at 7. If it was successful, note down to set the following settings in MotiQ thresholder: Set “1.0” at the setting “Scale down reference image for calculation”, disable the checkbox “Convert input and reference image…”, note down the best threshold method to use it at the setting “Threshold algorithm”. Continue at step 20.

---

7.	If it was difficult or impossible to find a good threshold, scale down the image by clicking on the menu entry “Image > Scale …”. In the upcoming “Scale” dialog, select an “X Scale:” of 0.5, a “Y Scale:” of 0.5, check the box “Average when downsizing”, and press “OK”. A window will pop up showing a downscaled version of the image. 
8.	Run step 5 on the downscaled image window and try to find a good threshold method. If this is not successful continue here at step 9. If this is successful, note down the following MotiQ thresholder settings: Set “0.5” at the setting “Scale down reference image for calculation”, disable the checkbox “Convert input and reference image…”, note down the best threshold method to use it at the setting “Threshold algorithm”. Continue at 20. 

---

9.	Close the window with the downscaled image.
10.	Go to the menu entry “Analyze > Set Measurements…” and make sure the box “Min & max gray value” is checked. Press “OK”
11.	Click on the window generated in step 2 (the window name starts with “MAX…”).
12.	Press “M” on the keyboard. A table will pop up showing the Min and Max gray value in your image. Note down the Min and Max value.
13.	Click on the menu entry “Image > Adjust > Brightness & Contrast”. In the upcoming “B&C” dialog, click “Set” and enter the Min and Max value noted down in 12 here as “Minimum displayed value” and “Maximum displayed value”, respectively.
14.	Press “OK” in the “Set Display Range” dialog.
15.	Press “Apply” in the “B&C” dialog.
16.	Click on the menu entry “Image > Type > 8-bit”
17.	Run step 5 on this image and try to find a good threshold method. If this is not successful, continue at 18. Otherwise, note down the following settings for MotiQ thresholder: Set “1.0” at the setting “Scale down reference image for calculation”, enable the checkbox “Convert input and reference image…”, note down the best threshold method to use it at the setting “Threshold algorithm”. Note that when applying the option “Convert input and reference image…” you may not draw any conclusions from the intensity parameters determined by MotiQ later! Continue at 20.

---

18.	Apply step 7 onto the current image, run step 5 on the downscaled image coming up, and try to find a good threshold method (see Note X). If this is not successful continue at 19. Otherwise, note down the following settings for MotiQ thresholder: Set “0.5” at the setting “Scale down reference image for calculation”, enable the checkbox “Convert input and reference image…”, note down the best threshold method to use it at the setting “Threshold algorithm”. Note that when applying the option “Convert input and reference image…” you may not draw any conclusions from the intensity parameters determined by MotiQ later! Continue at 20.

---

19.	Since all tries to find good settings for MotiQ thresholder failed, we can try to apply manual pre-processing methods. Close all windows except for the original window from which you made the maximum intensity projection. Blur this image by clicking on the menu entry “Process > Filter > Gaussian Blur”, select a Radius of 2 px, and press OK. Now repeat all steps from 2-18 on this image and if one of the tries is successful, you note down the settings and you will need to process all files before applying them to the workflow in 3 with the Gaussian Blur as you did in this step and override the .tif files with the blurred versions. Continue at 20.

---

20.	Repeat the tries from step 2 in this section for other images and make sure your selected type of settings also applies well to other images in your data set. If this is the case, this step is finished. If this is not the case, you need to try to customize the settings in a way that you can process all your images with the same settings.

## Notes
### Note 1 - what is a "good threshold"?
A "good threshold" correctly distinguishes foreground from background pixels and thus, can be well applied for "segmentation" of the image. A good threshold / a good segmentation means that the detected, foreground pixels represent pixels belonging to the object of interest (i.e., cells) whereas the non-detected, background pixels are pixels that do not refer to any object of interest. 

For the MotiQ analysis, it is acceptable if the foreground pixels also contain some pixels that should be rather considered as background pixels under the two following circumstances:

1.   If those pixels are directly adjacent to the cell pixels they may help to connect membrane protrusions and in that case are even advantageous: As they can thicken cell processes, they aid in detecting also cell processes that have very faint or noisy signals, hardly distinguishable from the background. 

2.   If the falsely as foreground detected pixels are representing small islands of very few pixels (e.g., 1-10) whereas the cell size is much larger, the segmentation is still acceptable, since small objects can be selected by the user to be omitted in the particle filtering step inbuilt in MotiQ 2D or 3D Analyzer. This filtering is controlled by the settings “Minimum particle area” (2D) or “Minimum particle volume” (3D). You can set a value at this parameter that is higher than the maximum number of pixels / voxels that you observe for such small particles emerging from falsely as foreground detected pixels and in turn, they will be removed by MotiQ 2D or 3D Analyzer.
