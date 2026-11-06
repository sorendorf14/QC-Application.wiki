After following the [tutorial for running the QC app](https://github.com/sorendorf14/QC-Application/wiki/Tutorial-for-Running-QC-Application) and you copy and paste the weblink that was output into a internet tab, if it works, you should see the following page (from now on called the graphical user interface or GUI). This page will go over what each part of the GUI is and how to work it. The specific section that will be focused on for each part will first be outlined in a red box to orient you to where we are looking during that part of the tutorial. The entire GUI will look like the following figure.

<img width="602" height="341" alt="std_entireapp_zoomout" src="https://github.com/user-attachments/assets/69042d0f-a91c-4ff6-93db-fda06a32abef" />

Pressure and temperature will automatically be selected and plot when properly loaded (given there are temperature and pressure data on your station). You can select which variables you would like to see by selecting or deselecting the variables located in the red box. 

<img width="1000" height="415" alt="app_var_redbox" src="https://github.com/user-attachments/assets/992758ec-608d-400d-b62b-dec421fb8fb4" />

The next part of the GUI is the information for what you have loaded in for QCing. The information in the red box reads the station name, station ID, month, and year for the loaded data. 

<img width="1000" height="415" alt="name_info_redbox" src="https://github.com/user-attachments/assets/e695300e-4d10-47b0-a3f9-e76b55646518" />

To change the marker size, you can select in the area in the next figure. It defaults at size six (6). 
<img width="1000" height="415" alt="markersize_redbox" src="https://github.com/user-attachments/assets/fdb1decd-a3ba-4c7d-831c-a0d9ba8f4b3e" />

Example with changing the marker size to two (2)
<img width="612" height="246" alt="plotly_markersize2" src="https://github.com/user-attachments/assets/c9352616-23fa-4d77-a9a2-aad25e27828a" />

Example with changing the marker size to 16.
<img width="609" height="234" alt="plotly_markersize16" src="https://github.com/user-attachments/assets/bbec28df-ee10-4f63-9c68-3921a4d327fb" />

There are multiple ways to zoom in on the data, but the one that is the easiest is the next section of the GUI.

<img width="1000" height="404" alt="xaxis_redbox" src="https://github.com/user-attachments/assets/405acf4a-3752-4bb8-b5d2-6987727c71cf" />

You are able to enter in the information for the "day range" which zooms in on the range of days you wish to show (e.g., to see two days of data - input "2"). You can also select the day you would like to center the data on (e.g., center on the fifteenth day of the month - input "15"). If you do not input a center date, it will default to centering on the 1st day of the month. If you zoom in on the data using this method, it will not reset the axes when you add/remove a variable on the plot, change the marker size, etc.

The following example shows two (2) days of data and is centered on the 15th of the month. 

<img width="613" height="233" alt="dayzoom_centerday15" src="https://github.com/user-attachments/assets/8805f3ad-f247-4415-88cf-a4076b107724" />

You are also able to set the y-axis limits for each variable. As in the x-axis modifications, the axes will not reset when there are changes in plotting. 

<img width="1000" height="422" alt="yaxis_redbox" src="https://github.com/user-attachments/assets/52cdb207-2de4-4de9-b36f-b056a089c3b0" />

The next section gives you the ability to turn on and off the "rules." The rules are explained in the [rules wiki](https://github.com/sorendorf14/QC-Application/wiki/Explanation-of-Rules). The data points marked under the rules are not automatically removed. You must still select them to remove them! The default option is to show the "rules."

<img width="1000" height="413" alt="rules_redbox" src="https://github.com/user-attachments/assets/b8cb5eec-2125-41c5-a712-14f44076fb97" />

The following image shows how the colors of plot changes when you turn on (top) or turn off (bottom) the rules: 

<img width="1000" height="529" alt="rm_rules_zoom" src="https://github.com/user-attachments/assets/cba7c1f0-c551-44bd-a706-3d0f88a8388d" />

Theres a menu (control?) bar that is standard to plotly graphs if you have used it before. These allow you to move around on the plots, change the use mode (e.g., remove data or pan), zoom in/out, save an image. If you haven't there is an explanation of what each icon does. 
<img width="1000" height="438" alt="bar_redbox" src="https://github.com/user-attachments/assets/0856e977-f6ef-4f28-9634-80f97908bb08" />

From left to right, the icons are save image, zoom (by drawing a box), pan, box select, lasso select, zoom in, zoom out, autoscale, and reset axes. You will be able to see what they are titled if you hover over the icon. I would highly recommend testing how each work before starting the QC process. 

<img width="200" height="29" alt="dwldpng" src="https://github.com/user-attachments/assets/71966f75-06a5-498f-b91a-57cfe307d314" />: Download plot as a png. Only saves the plot picture as it looks right now, no metadata or text files.

<img width="131" height="29" alt="zoom_icon" src="https://github.com/user-attachments/assets/1f978ebd-0658-4465-a6f9-809434747d75" />: Zoom in by drawing a box over a section of data.

<img width="134" height="29" alt="pan_icon" src="https://github.com/user-attachments/assets/34672dc6-8c9a-45e5-aac6-5eae446772e6" />: Pan that allows you to move the plot(s) around in all directions. This is the default selection when opening the data or altering other parts of the plot. 

<img width="133" height="29" alt="box_icon" src="https://github.com/user-attachments/assets/4c3d26ea-5894-49d7-bd90-ee41bb31e186" />: Box select. You use this icon to remove multiple data points at one time by dragging a box over the points you wish to remove. There is more information about this tool in the [remove data wiki](https://github.com/sorendorf14/QC-Application/wiki/Removing-Data-Tutorial).

<img width="131" height="29" alt="lasso_icon" src="https://github.com/user-attachments/assets/e41418ff-5a3a-47e4-b379-ed40291bd1e8" />: Lasso select. You use this icon to remove multiple data points at one time by drawing a shape over the points you wish to remove. There is more information about this tool in the [remove data wiki](https://github.com/sorendorf14/QC-Application/wiki/Removing-Data-Tutorial).

<img width="131" height="29" alt="zoomin_icon" src="https://github.com/user-attachments/assets/b9d2e7d1-149c-401d-88eb-b0fc829b80b1" />: Standard zoom in when clicking this button. 

<img width="133" height="29" alt="zoomout_icon" src="https://github.com/user-attachments/assets/84e923a2-210c-4ac9-aacc-af96c25b6ea9" />: Standard zoom out when clicking this button.

<img width="132" height="29" alt="autoscale_icon" src="https://github.com/user-attachments/assets/19e2c092-fb9e-4717-aaaa-db4baa44af66" />: Autoscale axes to fit. 

<img width="131" height="29" alt="resetaxes_img" src="https://github.com/user-attachments/assets/53b0d185-e623-43a2-88a2-7eadb960a09a" />: Reset axes to the default position

The plot is the next part of the GUI. As stated previously, you can select which variables you wish to plot. **NOTE: Panel temperature will plot on the temperature subplot and in a sea green color. You will not be able to remove any panel temperature data.** 

<img width="610" height="249" alt="paneltemp_temp_example" src="https://github.com/user-attachments/assets/f8af9cf9-88d5-447f-820b-05c132bcf3be" />

All variables will be black color for the standard data. The data marked by the "rules" (see below and [rules wiki](https://github.com/sorendorf14/QC-Application/wiki/Explanation-of-Rules) for more information) will be magenta. Data selected for removal will be dark grey, while the previous and next plotted months will be light grey as shown in the next plots. 

If you choose to plot the last few days of the previous month's data, you will see the light grey in the timeseries:

<img width="609" height="186" alt="prevmonth_qc" src="https://github.com/user-attachments/assets/43db08a5-6a14-4fd4-98f0-e2d5e4345b22" />

If you choose to plot the first few days of the next month's data, you will see the light grey in the timeseries:

<img width="603" height="183" alt="nextmonth_qx" src="https://github.com/user-attachments/assets/e8306608-f7b0-4119-babb-7d4d51fddcac" />

If you choose to plot the last few days of the previous month's data and the first few days of the next month's data, you will see the light grey in the timeseries: 

<img width="604" height="186" alt="bothmonths_QC" src="https://github.com/user-attachments/assets/fa2d1a3d-6e7c-4119-a2e2-8dbeb6a29e86" />

<img width="1000" height="494" alt="hoverbox_redbox" src="https://github.com/user-attachments/assets/5eb54192-8aa1-480f-a07d-78e3b1f87a22" />

The hover panel gives all the information for all the variables when you hover over one data point. In the standard AWS version, the hover panel gives the information for the date, time, temperature, pressure, wind speed, wind direction, relative humidity, delta temperature, and the observation ID number at the time that you are hovering over. There are multiple levels in the tall tower AWS version that will be discussed in the[tall tower wiki](https://github.com/sorendorf14/QC-Application/wiki/Tall-Tower-QC-Application).

<img width="139" height="110" alt="hover_panel" src="https://github.com/user-attachments/assets/b306dfee-53de-4cdc-b639-cceba08f7f53" />

Next to the hover panel, there is a box that number of data points that were selected to be removed.
<img width="1000" height="494" alt="selpts_redbox" src="https://github.com/user-attachments/assets/128c6ec1-6532-48ac-b642-815e28dbc2df" />

Next to the hover panel and data removal box, there is an undo button, a reset button, and a save data button. 
<img width="1000" height="494" alt="buttons_redbox" src="https://github.com/user-attachments/assets/e29d2bb1-3a00-41b9-9a36-318a78e757f5" />

The undo button reverses the last data point that was selected. **NOTE: There is currently an issue where ONLY the last data point is removed, including with using box and lasso select. It will not reverse the entire box/lasso selection. This will be addressed in future releases.** The reset button reverts the plots and change logs to the original values - it will erase/reset all progress to the original values. The save data button is the button that saves and outputs the QC'ed files, the change log, the QC data table csv, and the raw file that records all that was removed in this QC session. You can complete this at the end of QCing a station, or you can do this if you haven't finished and just wish to save your progress. You will be able to reload your progress using the reload data option if you wish to look back at what you have done or redo your QC and such. See [tutorial for running QC application](https://github.com/sorendorf14/QC-Application/wiki/Tutorial-for-Running-QC-Application) for more information on reloading the data and [file organization wiki](https://github.com/sorendorf14/QC-Application/wiki/File-Organization-and-Setup) and [output file readme](https://github.com/sorendorf14/QC-Application/blob/main/output_files/README.md) for more information on the files that are output when saving.  It is possible to close your computer and open it again for QCing on this app, but if the code is stopped in the terminal, your computer shuts down, or there is another issue I recommend saving the data before you stop just in case.

When you save the data, there may be a pop up asking for permission to save files. This is usually on google chrome and it is for the two change log and the QC log csv files that are output and saved in your Downloads folder (or wherever else internet downloads are saved on your computer; see [output files readme](https://github.com/sorendorf14/QC-Application/blob/main/output_files/README.md) for more information). These are mainly backup files for QC data in case we overwrite or want to see the progress of our changes. The QC'ed output files that are the final files are saved in the output paths that you defined in `filenames.csv`.

Underneath the previous section, the change log will appear when you begin to remove data. 
<img width="1000" height="494" alt="changelog_redbox" src="https://github.com/user-attachments/assets/f7ce0f9c-5ac4-4f2d-82c7-7cc2552797a3" />

When you first open the app, you will not be able to see anything except for the header of the table. When you QC data, it will populate the table with the information about the selected data point(s). It lists the date and time of the data point removed, what variable was removed, what the original value was and what value was replaced.
<img width="441" height="86" alt="changelog" src="https://github.com/user-attachments/assets/fabacda2-7347-4530-81df-f6c441efb973" />

This is especially helpful when you are deselecting data (adding the data back in) after you reload previously QC'ed data. There is more information about data removal in the [data removal tutorial](https://github.com/sorendorf14/QC-Application/wiki/Removing-Data-Tutorial).

There is a data table underneath the change log that is a record of all the information utilized in the app.
<img width="1000" height="494" alt="df_redbox" src="https://github.com/user-attachments/assets/ee274bbb-ccc1-4947-983d-3947b44bf385" />

This will be output in the QC log file, but you do not need to focus on this table. It is kept here for use in the app, and isn't necessary to your QC performance. 

The GUI for tall tower is almost exactly the same as the standard GUI. However, there are some changes in the hover data information and the variables that are detailed in the [tall tower wiki](https://github.com/sorendorf14/QC-Application/wiki/Tall-Tower-QC-Application). Now that you have an idea of what each part of the GUI does, you can move on to the [remove data tutorial](https://github.com/sorendorf14/QC-Application/wiki/Removing-Data-Tutorial). 