<p align="center">
  <i>This guide was written on March 04, 2023.</i>
</p>

---

MotiQ Cropper logs the ROIs that you select and saves them along with the cropped image. If you find out later that you missed out a cellular branch during cropping, you may repeat the cropping and use the selections you previously used and reapply them with modifications to include the missing branch.

In this guide you will find out how!

---

1.	Launch FIJI or ImageJ
2.	Open the original image from which you aim to crop cells by drag and drop into the status bar of FIJI / ImageJ.

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/222916720-d5c8a892-8a1c-42cb-8cc1-2e8171a590bf.png" width = 500>
</p>

3. Launch _MotiQ_Cropper_ via the menu entry Plugins > MotiQ > MotiQ Cropper.

4. Select the settings for _MotiQ_Cropper_ that you selected before and start _MotiQ_Cropper_.

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/222916521-94acaa09-0980-46a2-9c7c-9f24404f52ab.png" width = 900>
</p>

5. Drag and drop the ROI-Set .zip file from the previous cropping into the status bar of your ImageJ/FIJI. 

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/222916796-d5f69ffe-4300-4b23-a3c5-4052f2af7efd.png" width = 900>
</p>

6. In turn the loaded ROIs will appear in the ROI Manager window that pops up.

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/222916867-ff75ea6d-3abf-4671-8eb5-f9338b9e3497.png" width = 900>
</p>

7. Select the image plane in which you want to start cropping using the bar below the image that you aim to crop and select the corresponding ROI from the previous cropping in the ROI Manager (The number at the end of each ROI's name indicates the stack position it belonged to). 

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/222916927-58b085e7-e41b-4be1-9581-ac499099b4cb.png" width = 900>
</p>

8. Eventually modify the ROI if needed and confirm it to move to the next stack image.

9. Continue the cropping as usual until you reach the last stack image to be processed (read 10. - 14. before you finish the cropping!). During the cropping process, whenever you aim to pull up again an ROI from the previous cropping, select it from the ROI Manager as in 7. - 8.

10. While you re-cropped the cell, the ROI Manager has also logged the newly cropped ROIs. You can see now that the old ROIs and the new ROIs are logged (the old ROIs are the ROIs on the top of the list in the ROI Manager). When you finish the cropping, MotiQ Cropper will save all ROIs from the ROI Manager as the ROI log.

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/222917315-b9989084-125a-418f-a77d-f91b9d5a4e83.PNG" width = 900>
</p>

11. To avoid that you also save the "old" ROIs into the newly generated log file, delete them as follows. Click on the first "old" ROI in the ROI Manager. Then while holding shift on the keyboard click on the last "old" ROI in the ROI Manager.

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/222917397-a3bff7a9-89aa-4309-8754-73eaa5b4200d.png" width = 900>
</p>

12. Now delete the selected ROIs by clicking on the "Delete" button in the ROI Manager.

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/222917438-50a86cc6-4dce-4890-bc44-d5fcdb02c84a.png" width = 900>
   <br>
   <img src="https://user-images.githubusercontent.com/27991883/222917595-432c7543-7fa2-4293-ad32-9f5aeaedab41.png" width = 900>
</p>

13. You will now have to set the ROI for the last stack image. Note that you might see a ROI now that was from the "old" ROIs and does not match. For this last stack image you unfortunately cannot use any "old" ROI. But you may use one of the previously selected "new" ROIs by selecting it in the ROI Manager and then may modify it to fit to the last stack image.

14. Confirm the last ROI.

15. Now the re-cropping is done. MotiQ Cropper will have generated a new output file in the directory where the original image was stored (as usual).

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/222918616-803b3132-6686-4796-92e1-632702665114.png" width = 300>
</p>


---
