
Once you have familiarized yourself with the [QC GUI overview](https://github.com/sorendorf14/QC-Application/wiki/QC-Application-GUI-Explanation-overview) and the other tutorials, it will be easier to understand how the app works and how to QC the data. This section will go over how to remove the data during the QC process. Throughout the tutorial, I may use the term "select" data instead of removal, because at some points you will want to select the data to re-add it. "Remove" and "select" may be used interchangeably throughout this tutorial, but they mean the same thing in this context. Deselect is usually used to indicate that we are "adding" that data back (e.g., not removing the data for QC). 

There are three ways to select data for removal (or to be un-removed). You can click the points on the time series, you can use box select, and you can use lasso select. You will also be able to use all of these to de-select the data and add it back in. 

First showing the point select option. The following gif shows how you can click on any data point to select it. This will either remove the data point or add the data point back in if you are deselecting a data point.  

Example of point selection:
<img width="1080" height="608" alt="point_sel" src="https://github.com/user-attachments/assets/8f05db08-7f9f-42b7-be0c-afa7850c8203" />

Example of point deselection:
<img width="1080" height="608" alt="desel" src="https://github.com/user-attachments/assets/c17d4271-d267-43f8-9bb2-d10bdc7ed73e" />

There are issues with the functionality of deselecting a data point which you might see in the deselection gif. This is detailed below and in the [issues](https://github.com/sorendorf14/QC-Application/issues/). 
**NOTE - ISSUES: There is a [lag in the color changing when deselecting the data](https://github.com/sorendorf14/QC-Application/issues/2). You will be able to see the correct color if you hover over the data point, but it will not revert back to the original color until you click on another data point.  Additionally, there is a random lag in [data points being properly selected](https://github.com/sorendorf14/QC-Application/issues/3). We are working on fixing these bugs and will update this in future releases.** 

If you want to remove (or de-select) multiple points at the same time, you can using both box select and lasso select. With box select, you will select data points by dragging a box:
<img width="1080" height="608" alt="boxsel" src="https://github.com/user-attachments/assets/5b9dbec1-aec1-41c1-a9cd-82f483c394e0" />

The previous example is for wind speed. In this app, when wind speed is remove, wind direction at the corresponding time is also removed (and vice versa if you remove wind direction). You can see both of them removed in the change log and they will also be marked as removed in the wind direction plot. Additionally, when temperature is removed, delta temperature is also removed. The wind speed and wind direction the same for all levels in the tall tower QC app where the wind speed/direction are removed for the same level, but there is not any temperature sections removed. A zoomed in depiction of how both the wind speed and wind direction are removed after selecting them for removal.  

<img width="950" height="1000" alt="rmdata_b4_after_wspd_wdir" src="https://github.com/user-attachments/assets/57862231-61f1-4ba6-aab4-dffbef1b8936" />
<img width="612" height="197" alt="wspd_wdir_boxsel_rm" src="https://github.com/user-attachments/assets/f2323169-f85d-4e2c-a65f-af270b50ada3" />

You can remove the box (without deselecting the points) by double clicking inside or on the edges of the box. **Note: You usually have to be in box select to remove the box.**

Lasso select is similar, except you can drag the shape that you wish to use:

<img width="1080" height="608" alt="lasso_sel" src="https://github.com/user-attachments/assets/be25b4ca-308d-4845-9fa2-dfc8575b22ef" />

You can use both of these to de-select previously removed data, as exemplified below with the lasso select tool:

<img width="1080" height="608" alt="lasso_desel" src="https://github.com/user-attachments/assets/347c97b7-be8f-4589-b3ea-e0d3d4a4f208" />

You can use all of these methods to select or deselect the data. You do not need to use the same method to de-select as you did for selection. 

Look to the QC [gui](https://github.com/sorendorf14/QC-Application/wiki/QC-Application-GUI-Explanation-overview) explanation page to get more information on how to use the GUI and look at the [tall tower explanation]() to learn the differences between the standard and TT QC apps.

Another way to de-select or undo previously selected data is using the undo button. [This **ONLY** removes the last value in the change log.](https://github.com/sorendorf14/QC-Application/issues)
<img width="1080" height="608" alt="undo" src="https://github.com/user-attachments/assets/3f1a029f-24b1-4e7e-a43e-bd04bd4cd1a0" />

Panel temperature, voltage, previous and next months cannot have data removed. you may get an error about it but it shouldn't break your code. If you wanted to qc this data, you would have to go and edit this code. 

When you reload data that have already been QC'ed, the removed data points are marked in light blue as shown in the following example. 

<img width="953" height="291" alt="qcreload_prestemp" src="https://github.com/user-attachments/assets/79c83357-0f4f-4205-9430-3796b97cbf22" />

There are still data points within the rules marked in magenta if they were not previously removed. 




