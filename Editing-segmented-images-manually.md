# Editing segmented images manually
<p align="center">
  <i>This guide was written on March 04, 2023.</i>
</p>

Is it possible to edit the segmented branches manually and remove branches or cells from the segmented images?

Yes, you can do this manually in ImageJ or FIJI. In this guide you will find out how!

---

1.	Launch FIJI or ImageJ
2.	Open the output image from MotiQ Thresholder (file ending "_pBIN.tif" or "_BIN.tif") that you aim to manually edit by drag and drop into the status bar of FIJI / ImageJ.

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/215985889-84c362bc-83ed-4f85-945a-0b8159644e01.png" width = 500>
</p>

3. Launch the Auto Threshold dialog via the menu entry Image > Adjust > Auto Threshold.

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/222914416-bf3d6828-4f0e-4e77-9a0b-57aa09145aac.png" width = 400>
</p>

4. Drag both sliders to the very left so that next to the sliders "0"s are displayed. Now you can very well see what the "semi-binarized" image shows as foreground (original intensity values) and background (red).

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/222914449-d6687a6a-7c6a-4321-9795-1b2b170330a5.png" width = 400>
</p>

5. Move to a plane where you would like to remove a particle from the image or where you would like to separate two cells.

6. Circumscribe the pixels / particle that you want to remove with an ROI. If you aim to separate two particles circumscribe a group of pixels between the two particles that you aim to separate to create a gap between the particles.

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/222914558-86c723b5-d9c8-4321-873c-98115407caa9.png" width = 400>
</p>

7. Press the backspace key on your keyboard. It set the pixels within the selection to 0.0, so to "background".

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/222914608-9415494d-6f88-4ba0-b756-1a97f2120d1b.png" width = 400>
</p>

8. If the particle you aimed to remove is present in multiple z slices, remove it in all z slices where it is present by repeating steps 5-7. 

9. Repeat steps 5-8 until you removed all particles you aimed to remove manually.

10. Save the image under a new filename (to log that you manually edited the image) by going to the menu entry File > Save As > Tiff..., selecting a new name (e.g., the old filename + the suffix "_ed" (for "edited")), and confirming the saving process.

11. Close the image in FIJI.

---