# Step-by-step guide to find good _MotiQ 3D Analyzer_ settings
<p align="center">
  <i>This guide was written on January 31, 2023 - it applies for MotiQ 3D Analyzer version v0.2.0 (contained in <a href="https://github.com/hansenjn/MotiQ/releases/tag/v0.2.0">this MotiQ release</a>).</i>
</p>

This guide shows you how to systematically find good MotiQ 3D Analyzer settings for your data set. Not all settings that you can use in MotiQ 3D Analyzer can be easily tested manually. Thus, for some of those you may need to perform multiple cycles of running MotiQ 3D Analyzer, scrutinizing the results, and eventually further adjusting the settings (see below). We sectioned this guide by the different headings you find in the MotiQ 3D Analyzer settings dialog: [**Calibration**](), [**Particle Filtering**](), [**Calculation**](), and [**Output**]().

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/215990942-14dfad1f-5de4-42ee-981c-a044db5fbed4.PNG" width = 500>
</p>

---

## Step A: Find out the settings nested under _Calibration_

1. Launch FIJI or ImageJ
2. Open an output image from MotiQ Thresholder (file ending "_pBIN.tif" or "_BIN.tif") by drag and drop into the status bar of FIJI / ImageJ.

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/215985889-84c362bc-83ed-4f85-945a-0b8159644e01.png" width = 500>
</p>

3. Display the calibration settings of the image via the menu entry Image > Properties in FIJI/ImageJ.

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/215986983-884452cc-ea12-47c8-89a2-ac5ec0d66790.PNG" width = 500>
</p>

4. Do the values indicated here match the calibration information that your microscope indicates you during acquisition? Verify in particular that `Pixel width`, `Pixel height`, `Voxel depth` (the distance between different slices in a 3D image), and `Unit of length` (the calibration unit in which pixel width/height and voxel depth are given) in this dialog are correct. Side note: "µm" and "micron" can be used here interchangeably and indicate the same unit. If you are analyzing a time-lapse image make sure that the `Frame Interval` field contains the correct frame interval time and unit. E.g., for a frame interval of 90 seconds, the `Frame interval` field should specify either "90 sec" or "1.5 min". Also float values are allowed here, such as "0.02 sec" for a frame interval of 20 ms. The fields `Channels`, `Slices`, `Frames`, `Origin` do not matter for calibration information and can be ignored at this step.

5. If you can answer step 4 with Yes (all values verified are correct), note down that in MotiQ 3D Analyzer settings you will later need to unclick the checkbox "Re-calibrate" and you can leave all other field under "Calibration" to default values since they are obsolete when you un-selected "Re-calibrate image".

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/215989344-5806d6be-6271-48fd-bc2c-b460d8f4d46d.png">
</p>

6. If you answered step 5 with No (some or all values stored as calibration data in the image properties are wrong), note down that in MotiQ 3D Analyzer settings you will later need to make sure that the "Re-calibrate image" checkbox is activated and fill out all fields under the "Calibration" heading with the correct values for your image. The parameter "length calibration" in MotiQ 3D Analyzer refers to the "pixel width" or "pixel height" displayed in the image-properties dialog.

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/215989786-d2f62072-49e5-471f-b5bd-f41cae6e97a4.png">
</p>

---

## Step B: Find out the settings nested under _Particle Filtering_
1. Launch FIJI or ImageJ (if not yet open)
2. Open an output image from MotiQ Thresholder (file ending "_pBIN.tif" or "_BIN.tif") by drag and drop into the status bar of FIJI / ImageJ (if not yet open).

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/215985889-84c362bc-83ed-4f85-945a-0b8159644e01.png" width = 500>
</p>

3. Launch the Auto Threshold dialog via the menu entry Image > Adjust > Auto Threshold.

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/215997330-bf4a5d5f-72c9-4286-8460-8675a336fb6c.PNG" width = 500>
</p>

4. Drag both sliders to the very left so that next to the sliders "0"s are displayed. Now you can very well see what the "semi-binarized" image shows as foreground (original intensity values) and background (red).

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/215999429-e34e2380-af4c-47e4-83c6-feccc67b7f8d.PNG" width = 500>
</p>

5. No investigate the image by passing through the z planes. Look for particles that do not belong to a cell (low intensity level, not conencted to a cell / remote from the cell, examples indicated with blue arrows below).

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/216009872-7d5eb282-68f7-4c44-bf6b-b368fe725ca7.PNG" width = 800>
</p>

6. Count how many pixels / voxels these small particles feature (also consider that they stretch across multiple planes eventually) and note down the values.

<p align="center">
   <i>This montage of images shows multiple different slices ("z" 14-19) for a small region of the image to visualize how to calculate particles that stretch across planes. I</i>
   <br>
   <br>
   <img src="https://user-images.githubusercontent.com/27991883/216014389-6008eae7-f278-4b96-aa48-cae70cb78513.PNG" width = 200>
</p>

7. If you plan to automatically detect cells in the image (without using MotiQ Cropper), go on at step (TBW). Otherwise go on reading here.

8. Estimate how many pixels/voxels the smallest particles belonging to a cell that you cropped out have. Try to find a branch that is small or not connected to the cell soma.

To be continued.

---

## Step C: Find out the settings nested under _Calculation_
To be written

---

## Step D: Find out the settings nested under _Output_
To be written

