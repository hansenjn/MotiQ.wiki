# Step-by-step guide to find optimal MotiQ thresholder settings
<p align="center">
  <i>This guide was written on Dec 30, 2022 and updated on January 31, 2023 - it applies for MotiQ thresholder version v0.1.3 (contained in <a href="https://github.com/hansenjn/MotiQ/releases/tag/v0.2.0">this MotiQ release</a>).</i>
</p>

This guide shows you how to manually find good / better settings for MotiQ thresholder.

1.	Launch FIJI or ImageJ
2.	Open a representative image from your data set to be analyzed.
---
3.	OPTIONAL: If your image is a multi-channel image, note that MotiQ can only process single-channel images. In that case you need to split it first for the test here and also for MotiQ analysis. 

	Your image is a multi-channel if it shows a C bar in FIJI, which allows you to swap between channels:
<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/215817608-aff397f9-6327-414c-b63d-a17abd67e6b1.PNG" width = 240>
</p>
	To split the channels go to Image > Color > Split Channels ... in FIJI:
<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/215818401-da265190-c483-439f-9b3c-2d34de30256e.png" width = 480>
</p>
	Now you need to select the window for the channel you aim to reconstruct the cells from and proceed with this one.

---
4.	If you are analyzing a 3D image (which would contain multiple “slices”), create a maximum projection by clicking on the menu entry “Image > Stacks > Z Project…” in FIJI, select “Max Intensity” as Projection type (if not already selected), do not change the values for Start and Stop slice, and press OK. Proceed on the following steps with the “MAX…” image window that is produced now.

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/215819189-c0ef70a2-e14a-42b0-b2f1-8678b93136e0.png" width = 200>
</p>

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/215820034-11672acf-cf8e-441c-9513-00d10a9a5716.png" width = 520>
</p>

5.	Launch the “Threshold” dialog via the menu entry “Image > Adjust > Threshold…”
6.	Now those regions in the image will be marked red that the selected threshold will pick up as “macrophage pixels”

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/215820457-122aa5df-0972-4392-b02e-00b4c9dbcfd0.png" width = 480>
</p>

7.	Open the selection box where “Default” is written and try to find a "good threshold algorithm" (see [Note 1](https://github.com/hansenjn/MotiQ/wiki/Find-MotiQ-Thresholder-Settings#note-1---what-is-a-good-threshold) below) that detects “macrophage pixels” but not background pixels from the list of available thresholds (e.g., Huang, Triangle, MinError).

<p align="center">
   <i>In the following example images you can see that for the tested image "Huang" seems to detect all processes, whereas "Li" and "Otsu" do not detect all processes of the cell. "MinError" seems to detect slightly too much,more than just the pixels belonging to the processes.</i>
   <br>
   <img src="https://user-images.githubusercontent.com/27991883/210097229-290eb981-47ad-4c5d-80c6-d480f6079535.png" width = 200>
   <br>
   <img src="https://user-images.githubusercontent.com/27991883/215820750-928b3fe8-5f11-4dd9-a82b-ad428d0f8d6f.png" width = 500>
   <br>
   <img src="https://user-images.githubusercontent.com/27991883/215820848-f573f547-2034-4260-a3b6-c68e4d03862f.png" width = 500>
   <br>
   <img src="https://user-images.githubusercontent.com/27991883/215820921-ef9284b6-fa7a-4e4b-af5a-c3fd5d11588a.png" width = 500>
   <br>
   <img src="https://user-images.githubusercontent.com/27991883/215821693-4b148a83-de48-430b-afb5-2bdb571ce606.png" width = 500>
   <br>
</p>


8.	If finding a "good threshold algorithm" (see [Note 1](https://github.com/hansenjn/MotiQ/wiki/Find-MotiQ-Thresholder-Settings/_edit#note-1---what-is-a-good-threshold) below) was not successful, continue at 9. If it was successful, note down to set the following settings in MotiQ thresholder: Set “1.0” at the setting “Scale down reference image for calculation”, disable the checkbox “Convert input and reference image…”, note down the best threshold method to use it at the setting “Threshold algorithm”. Continue at step 22.

---

9.	If it was difficult or impossible to find a good threshold, scale down the image by clicking on the menu entry “Image > Scale …”. In the upcoming “Scale” dialog (see also [Note 2](https://github.com/hansenjn/MotiQ/wiki/Find-MotiQ-Thresholder-Settings#note-2---understanding-why-down-scaling-and-adjusting-minmax-displayed-value8-bit-conversion-can-help-with-the-segmentation)), select an “X Scale:” of 0.5, a “Y Scale:” of 0.5, check the box “Average when downsizing”, leave all other settings to default, and press “OK”. A window will pop up showing a downscaled version of the image. 

<p align="center">
   <i>Do not change the values width height or depth from the default values given in your specific dialog! They may be different from the values in this screenshot, but this would still be correct.</i>
   <br>
   <img src="https://user-images.githubusercontent.com/27991883/215823284-7f93e62d-a12a-456c-b609-8704b8ff3a06.png" width = 200>
   <img src="https://user-images.githubusercontent.com/27991883/215823646-6e18da4b-7f91-426f-9e17-6d9a751be39a.png" width = 800>
</p>

10.	Run step 5-7 on the downscaled image window and try to find a good threshold method. If this is not successful continue here at step 11. If this is successful, note down the following MotiQ thresholder settings: Set “0.5” at the setting “Scale down reference image for calculation”, disable the checkbox “Convert input and reference image…”, note down the best threshold method to use it at the setting “Threshold algorithm”. Continue at 22.

<p align="center">
   <i>Testing threshold algorithms for the down-scaled example image. MinError detects too many pixels, Otsu too few pixels, Huang seems to detect most pixels belonging to the cell and almost no background pixels.</i>
   <br>
   <img src="https://user-images.githubusercontent.com/27991883/215824215-7ca14eb2-a3bc-47ee-8c20-c4ea8541cbe5.png" width = 800>
   <br>
   <img src="https://user-images.githubusercontent.com/27991883/215824155-2c73b4c8-e747-4e32-92f3-27abd3d40d80.png" width = 800>
   <br>
   <img src="https://user-images.githubusercontent.com/27991883/215824360-a03ff813-37c5-4ac1-b4d4-8d4582cf9f36.png" width = 800>
</p>
 
---

11.	Close the window with the down-scaled image.
12.	Go to the menu entry “Analyze > Set Measurements…” and make sure the box “Min & max gray value” is checked. Press “OK”

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/215827515-33d27199-1e15-4103-b806-01dc87ef9cb6.png" width = 300>
</p>

13.	Click on the window generated in step 4 (the window name starts with “MAX…”).
14.	Press “M” on the keyboard. A table will pop up showing the Min and Max gray value in your image. Note down the Min and Max value.

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/215828489-35791788-bd7b-4327-9d51-d5f397f9bc55.png" width = 650>
</p>

15.	Click on the menu entry “Image > Adjust > Brightness & Contrast”. In the upcoming “B&C” dialog, click “Set” and enter the Min and Max value noted down in 15 here as “Minimum displayed value” and “Maximum displayed value”, respectively.

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/215828815-b9965cb6-565a-4364-b496-5fb2d2470aee.png" width = 650>
</p>

16.	Press “OK” in the “Set Display Range” dialog.
17.	Press “Apply” in the “B&C” dialog. If a dialog appears that asks you to apply to all slice images (similar to the following screenshot), press OK in this dialog.


<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/215829020-46364653-be21-415d-9d15-7e59e1f00a6a.png" width = 200>
</p>


18.	Click on the menu entry “Image > Type > 8-bit”. 

<p align="center">
   <i>This will change the image to save the pixel data in the 8-bit range, which you can verify in the top of the image.
   </i>
   <br>
   <img src="https://user-images.githubusercontent.com/27991883/215829630-f841974c-9312-4051-8d17-279b7af364e0.png" width = 400>
</p>

19.	Run step 5-7 on this image and try to find a good threshold method. If this is not successful, continue at 20. Otherwise, note down the following settings for MotiQ thresholder: Set “1.0” at the setting “Scale down reference image for calculation”, enable the checkbox “Convert input and reference image…”, note down the best threshold method to use it at the setting “Threshold algorithm”. Note that when applying the option “Convert input and reference image…” you may not draw any conclusions from the intensity parameters determined by MotiQ later! Continue at 22.

<p align="center">
   <i>Testing threshold algorithms for the down-scaled example image. MinError detects too many pixels, Li or Otsu too few pixels, Huang seems to detect most pixels belonging to the cell and almost no background pixels.</i>
   <br>
   <img src="https://user-images.githubusercontent.com/27991883/215830074-dedd22be-732f-41f6-b762-b25e460ceee8.png" width = 700>
   <br>
   <img src="https://user-images.githubusercontent.com/27991883/215830248-0ad9910d-7dd3-4648-99a0-3a256d6c7f18.png" width = 700>
   <br>
   <img src="https://user-images.githubusercontent.com/27991883/215829924-ca1aa19a-8792-4adb-ab9c-e86b537e59c1.png" width = 700>
   <br>
   <img src="https://user-images.githubusercontent.com/27991883/215829840-203a64db-722e-437b-811f-123525c61a3b.png" width = 700>
</p>

---

20.	Apply step 9 onto the current image, run step 5-7 on the downscaled image coming up, and try to find a good threshold method (see Note X). If this is not successful continue at 21. Otherwise, note down the following settings for MotiQ thresholder: Set “0.5” at the setting “Scale down reference image for calculation”, enable the checkbox “Convert input and reference image…”, note down the best threshold method to use it at the setting “Threshold algorithm”. Note that when applying the option “Convert input and reference image…” you may not draw any conclusions from the intensity parameters determined by MotiQ later! Continue at 22.

---

21.	Since all tries to find good settings for MotiQ thresholder failed, we can try to apply manual pre-processing methods. Close all windows except for the original window from which you made the maximum intensity projection. Blur this image by clicking on the menu entry “Process > Filter > Gaussian Blur”, select a Radius of 2 px, and press OK. Now repeat all steps from 2-18 on this image and if one of the tries is successful, you note down the settings and you will need to process all files before applying them to the workflow in 3 with the Gaussian Blur as you did in this step and override the .tif files with the blurred versions. Continue at 20.

---

22.	Repeat the tries from step 2 in this section for other images and make sure your selected type of settings also applies well to other images in your data set. If this is the case, this step is finished. If this is not the case, you need to try to customize the settings in a way that you can process all your images with the same settings.

## Notes
### Note 1 - what is a "good threshold"?
A "good threshold" correctly distinguishes foreground from background pixels and thus, can be well applied for "segmentation" of the image. A good threshold / a good segmentation means that the detected, foreground pixels represent pixels belonging to the object of interest (i.e., cells) whereas the non-detected, background pixels are pixels that do not refer to any object of interest. You will find a few examples further below in this Note.

Note also that for the MotiQ analysis, it is acceptable if the foreground pixels also contain some pixels that should be rather considered as background pixels under the two following circumstances:

1.   If those pixels are directly adjacent to the cell pixels (e.g., brown and yellow arrows in the example segmentation below), they may help to connect membrane protrusions (e.g., yellow arrow in example image below) and in that case are even advantageous: As they can thicken cell processes, they aid in detecting and connecting also cell processes that have very faint or noisy signals, hardly distinguishable from the background. 

2.   If the falsely as foreground detected pixels are representing small islands of very few pixels (e.g., 1-10 pixels, see blue arrows in example segmentation below) whereas the cell size is much larger, the segmentation is still acceptable, since small objects can be selected by the user to be omitted in the particle filtering step inbuilt in MotiQ 2D or 3D Analyzer. This filtering is controlled by the settings “Minimum particle area” (2D) or “Minimum particle volume” (3D) (e.g., ![image](https://user-images.githubusercontent.com/27991883/215863556-24f2b221-8616-42c7-a715-1f1fff0bcf1f.png)). You can set a value at this parameter that is higher than the maximum number of pixels / voxels that you observe for such small particles emerging from falsely as foreground detected pixels and in turn, they will be removed by MotiQ 2D or 3D Analyzer.

<p align="center">
   <i>Segmentation mask (red) before (left) and after (right) removing small particles (blue arrows).<br>Falsely as foreground detected pixels adjacent to the cell (yellow and brown arrow) can be accepted since they may aid in connecting thin processes (yellow arrow).</i>
   <br>
   <img src="https://user-images.githubusercontent.com/27991883/215862278-2fa3892d-f2cf-46bb-bdd6-b14ea9be4744.PNG" width = 400>
   <img src="https://user-images.githubusercontent.com/27991883/215875368-0c9d33a5-15e4-4a4c-a3a4-bef4f5a6e171.png" width = 400)
</p>

#### Example 1

<p align="center">
   <i>Original image:</i>
   <br>
   <img src="https://user-images.githubusercontent.com/27991883/215831486-2c242900-b90d-4be2-af73-702ed4eb15ae.png" width = 300>
   <br><br>
   <i>Good segmentation</i>
   <br>
   <img src="https://user-images.githubusercontent.com/27991883/215831862-c0066f62-83e4-44af-9479-e92fc3f506ea.png" width = 300>
   <img src="https://user-images.githubusercontent.com/27991883/215832157-7d31956c-228d-4f22-a283-1522eb60691a.png" width = 300>
   <br><br>
   <i>Bad segmentation - Problem: Many background pixels detected as foreground pixels</i>
   <br>
   <img src="https://user-images.githubusercontent.com/27991883/215831631-3533ba6f-1ad3-4e5c-9533-09991997387b.png" width = 300>
   <br><br>
   <i>Bad segmentation - Problem: Many foreground pixels detected as background pixels (blue arrows highlight wrong-classified pixels in the challenging image)</i>
   <br>
   <img src="https://user-images.githubusercontent.com/27991883/215831666-d2828321-c968-49e1-9147-830b23a26bdc.png" width = 300>
   <img src="https://user-images.githubusercontent.com/27991883/215831773-6bc622a9-ac87-4600-ae36-6082ff605879.png" width = 300>
   <img src="https://user-images.githubusercontent.com/27991883/215832066-1384015f-0bc3-4f44-9944-6bdfcb681667.png" width = 300>
</p>


#### Example 2

<p align="center">
   <i>Original image:</i>
   <br>
   <img src="https://user-images.githubusercontent.com/27991883/215834683-7282b95d-6bb7-4903-a21f-e5c00347ee97.png" width = 400>
   <br><br>
   <i>Good segmentations. Note that the second shown segmentation is not optimal since there are gaps within processes where the pixels are not perfectly connected (see blue arrow for example gap). This will make automated detection hard and require manual cropping of individual cells with MotiQ Cropper before using MotiQ Thresholder.</i>
   <br>
   <img src="https://user-images.githubusercontent.com/27991883/215834766-5de82acb-5112-462e-9567-0dd1a030bb65.png" width = 400>
   <img src="https://user-images.githubusercontent.com/27991883/215835035-ef6dda46-f4c4-4350-b136-17a966113431.png" width = 400>
   <br><br>
   <i>The following image also shows a great segmentation, although this is not obvious from the maximum intensity projection. The maximum intensity projection looks like the threshold algorithm may reveal slightly too many background as foreground pixels, but when looking at an individual slice in the stack, segmented with the same threshold value, it looks great. Note that the small background patches falsely detected as foreground can be filtered out with a size filter and the rough edges are no problem if a Gaussian sigma is set high enough in MotiQ 3D Analyzer before skeletonization. To see how you can check whether a threshold algorithm tested on a maximum projection looks on a stack image, see 
<a href="https://github.com/hansenjn/MotiQ/wiki/Find-MotiQ-Thresholder-Settings#note-3---how-can-i-test-manually-how-a-threshold-determined-in-a-maximum-projection-performs-on-a-whole-3d-image-stack">Note 3 below</a></i>
   <br>
   <img src="https://user-images.githubusercontent.com/27991883/215835604-e3a92274-8a37-42d8-8c3c-e9b4c55afa0f.png" width = 800>
   <br><br>
   <i>Bad segmentation - Problem: Many foreground pixels detected as background pixels (blue arrows highlight wrong-classified pixels in the challenging image)</i>
   <br>
   <img src="https://user-images.githubusercontent.com/27991883/215834797-eeb69584-cccb-4924-9040-1eed280b0f4b.png" width = 400>
</p>

---

### Note 2 - understanding why down-scaling and adjusting min/max displayed value+8-bit conversion can help with the segmentation
Please see the supplementary notes and figures in the [original MotiQ publication](https://doi.org/10.1091/mbc.E21-11-0585), which provide more details.

---

### Note 3 - how can I test manually how a threshold determined in a maximum projection performs on a whole 3D image stack?
When you test threshold algorithms (see above), you may want to also assess how a threshold performs on the image stack. In particular, in crowded regions, it can be hard to assess the performance based on the maximum intensity projection. To visualize a threshold on the stack perform the following:
1. Note down the threshold values (see blow marks in screenshot below) when testing a threshold algorithm on the maximum intensity projection.

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/215877042-bfffa5e2-b62e-414d-9223-3d2b69c84da8.png" width = 280>
</p>

2. Open the image stack corresponding to the maximum intensity projection or if opened click on the respective window showing the whole stack.

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/215877223-fa562692-7832-49d5-b413-216ba75da744.png" width = 800>
</p>

3. Click on the Threshold dialog and click set in the dialog:

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/215877414-49b6bb3c-7a4a-4129-af41-68bda581a066.png" width = 800>
</p>

4. Insert the threshold values that you noted down as lower and upper threshold value and press "OK".

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/215877634-ac49911e-6e56-4c3c-9d0a-2facf4e978da.png" width = 800>
</p>

5. Now you can see how the threshold performs on the stack and can even scroll through the stack.

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/215877820-d5bf127f-df09-41b2-8e17-996e01f71082.png" width = 800>
   <img src="https://user-images.githubusercontent.com/27991883/215877877-14dcaff9-b3ee-4955-8809-d3b40d1db0da.png" width = 800>
</p>