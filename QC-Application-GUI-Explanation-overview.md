After following the [tutorial for running the QC app](https://github.com/sorendorf14/QC-Application/wiki/Tutorial-for-Running-QC-Application) and you copy and paste the weblink that was output into a internet tab, if it works, you should see the following page (from now on called the graphical user interface or GUI). This page will go over what each part of the GUI is and how to work it. The entire GUI will look like the following figure.

<img width="602" height="341" alt="std_entireapp_zoomout" src="https://github.com/user-attachments/assets/69042d0f-a91c-4ff6-93db-fda06a32abef" />

Pressure and temperature will automatically be selected and plot when properly loaded (given there are temperature and pressure data on your station). You can select which variables you would like to see by selecting or deselecting the variables located in the red box. **NOTE: Panel temperature will plot on the temperature subplot and a sea green color. You will not be able to remove any panel temperature data.** All variables will be black color for the standard data. The data marked by the "rules" (see below and [rules wiki]() for more information) will be magenta. Data selected for removal will be dark grey, while the previous and next plotted months will be light grey. 

<img width="1200" height="515" alt="app_var_redbox" src="https://github.com/user-attachments/assets/992758ec-608d-400d-b62b-dec421fb8fb4" />

The next part of the GUI is the information for what you have loaded in for QCing. The information in the red box reads the station name, station ID, month, and year for the loaded data. 
<img width="1200" height="365" alt="name_info_redbox" src="https://github.com/user-attachments/assets/e695300e-4d10-47b0-a3f9-e76b55646518" />

To change the marker size, you can select in the area in the next figure. It defaults at size six (6). 
<img width="1200" height="515" alt="markersize_redbox" src="https://github.com/user-attachments/assets/fdb1decd-a3ba-4c7d-831c-a0d9ba8f4b3e" />

Example with changing the marker size to two (2)
<img width="612" height="246" alt="plotly_markersize2" src="https://github.com/user-attachments/assets/c9352616-23fa-4d77-a9a2-aad25e27828a" />
Example with changing the marker size to 16
<img width="609" height="234" alt="plotly_markersize16" src="https://github.com/user-attachments/assets/bbec28df-ee10-4f63-9c68-3921a4d327fb" />

There are multiple ways to zoom in on the data, but the one that is the easiest is the next section of the GUI.

<img width="1200" height="504" alt="xaxis_redbox" src="https://github.com/user-attachments/assets/405acf4a-3752-4bb8-b5d2-6987727c71cf" />

You are able to enter in the information for the "day range" which zooms in on the range of days you wish to show (e.g., to see two days of data - input "2"). You can also select the day you would like to center the data on (e.g., center on the fifteenth day of the month - input "15"). If you do not input a center date, it will default to centering on the 1st day of the month. If you zoom in on the data using this method, it will not reset the axes when you add/remove a variable on the plot, change the marker size, etc.

The following example shows two (2) days of data and is centered on the 15th of the month. 

<img width="613" height="233" alt="dayzoom_centerday15" src="https://github.com/user-attachments/assets/8805f3ad-f247-4415-88cf-a4076b107724" />

You are also able to set the y-axis limits for each variable. As in the x-axis modifications, the axes will not reset when there are changes in plotting. 
<img width="1200" height="522" alt="yaxis_redbox" src="https://github.com/user-attachments/assets/52cdb207-2de4-4de9-b36f-b056a089c3b0" />



The next section gives you the ability to turn on and off the "rules." The rules are explained in the [rules wiki](). The data points marked under the rules are not automatically removed. You must still select them to remove them! The default option is to show the "rules."

<img width="1200" height="513" alt="rules_redbox" src="https://github.com/user-attachments/assets/b8cb5eec-2125-41c5-a712-14f44076fb97" />


The following image shows how the colors of plot changes when you turn on (top) or turn off (bottom) the rules: 
<img width="1200" height="779" alt="rm_rules_zoom" src="https://github.com/user-attachments/assets/cba7c1f0-c551-44bd-a706-3d0f88a8388d" />

Theres a menu (control?) bar that is standard to plotly graphs if you have used it before. These allow you to move around on the plots, change the use mode (e.g., remove data or pan), zoom in/out, save an image. If you haven't there is an explanation of what each icon does. 
<img width="5454" height="2342" alt="bar_redbox" src="https://github.com/user-attachments/assets/0856e977-f6ef-4f28-9634-80f97908bb08" />

From left to right, the icons are save image, zoom (by drawing a box), pan, box select, lasso select, zoom in, zoom out, autoscale, and reset axes. You will be able to see what they are titled if you hover over the icon. I would highly recommend testing how each work before starting the QC process. 

<img width="200" height="30" alt="dwldpng" src="https://github.com/user-attachments/assets/71966f75-06a5-498f-b91a-57cfe307d314" /><img width="131" height="29" alt="zoom_icon" src="https://github.com/user-attachments/assets/1f978ebd-0658-4465-a6f9-809434747d75" /><img width="134" height="29" alt="pan_icon" src="https://github.com/user-attachments/assets/34672dc6-8c9a-45e5-aac6-5eae446772e6" /><img width="133" height="32" alt="box_icon" src="https://github.com/user-attachments/assets/4c3d26ea-5894-49d7-bd90-ee41bb31e186" /><img width="131" height="27" alt="lasso_icon" src="https://github.com/user-attachments/assets/e41418ff-5a3a-47e4-b379-ed40291bd1e8" />
<img width="131" height="29" alt="zoomin_icon" src="https://github.com/user-attachments/assets/b9d2e7d1-149c-401d-88eb-b0fc829b80b1" />
<img width="133" height="28" alt="zoomout_icon" src="https://github.com/user-attachments/assets/84e923a2-210c-4ac9-aacc-af96c25b6ea9" />
<img width="131" height="27" alt="resetaxes_img" src="https://github.com/user-attachments/assets/53b0d185-e623-43a2-88a2-7eadb960a09a" />





<img width="519" height="215" alt="toppartofapp_infopanel" src="https://github.com/user-attachments/assets/99bcc595-40ba-421b-bf8c-c42573bc3169" />

<img width="567" height="48" alt="save_data_panel" src="https://github.com/user-attachments/assets/562dc500-660e-4563-8c4a-74a44b46d770" />

<img width="953" height="291" alt="qcreload_prestemp" src="https://github.com/user-attachments/assets/42fc744a-56ee-4b60-a903-f417087c0538" />

hover panel 
<img width="139" height="110" alt="hover_panel" src="https://github.com/user-attachments/assets/b306dfee-53de-4cdc-b639-cceba08f7f53" />



<img width="131" height="27" alt="lasso_icon" src="https://github.com/user-attachments/assets/04950c3e-f375-4d48-a25f-a4d862e715f6" />
<img width="134" height="29" alt="pan_icon" src="https://github.com/user-attachments/assets/1e083861-1c11-4c4c-b6bc-fbfe2144bd3d" />
<img width="953" height="291" alt="qcreload_prestemp" src="https://github.com/user-attachments/assets/4dd41cc8-8c57-4319-8871-8c2cb9397b78" />
<img width="131" height="29" alt="zoom_icon" src="https://github.com/user-attachments/assets/757de9a8-4acd-4402-a048-563feb306744" />

<img width="960" height="281" alt="qcreload_temp_wspd_wdir" src="https://github.com/user-attachments/assets/1cd8dd2e-76a6-44b2-b52f-6052005ba709" />
<img width="131" height="27" alt="resetaxes_img" src="https://github.com/user-attachments/assets/13449502-95df-48f2-9068-6ff6ef9a618c" />
<img width="1200" height="779" alt="rm_rules_zoom" src="https://github.com/user-attachments/assets/4041b2f6-2f5f-4f4e-84b9-75df7568fbe1" />
<img width="612" height="233" alt="zoom1_startmonth" src="https://github.com/user-attachments/assets/968e7847-758e-4174-949e-5b0ae78bcdf0" />
<img width="131" height="29" alt="zoomin_icon" src="https://github.com/user-attachments/assets/f323e65f-bbb7-4ddc-a657-b04d3d055102" />
<img width="133" height="28" alt="zoomout_icon" src="https://github.com/user-attachments/assets/b54d2586-cd06-49c3-8371-41a88060f760" />

<img width="567" height="48" alt="save_data_panel" src="https://github.com/user-attachments/assets/de58b88e-b9eb-49d5-a922-5d7e10f49d6d" />

<img width="603" height="183" alt="nextmonth_qx" src="https://github.com/user-attachments/assets/e8306608-f7b0-4119-babb-7d4d51fddcac" />
<img width="610" height="249" alt="paneltemp_temp_example" src="https://github.com/user-attachments/assets/f8af9cf9-88d5-447f-820b-05c132bcf3be" />
<img width="612" height="246" alt="plotly_markersize2" src="https://github.com/user-attachments/assets/98055951-c394-4b37-9819-cfb768458961" />
<img width="609" height="234" alt="plotly_markersize16" src="https://github.com/user-attachments/assets/0414ca73-5f1e-47bf-953b-1ce1ed399f1d" />
<img width="609" height="186" alt="prevmonth_qc" src="https://github.com/user-attachments/assets/43db08a5-6a14-4fd4-98f0-e2d5e4345b22" />

Figure x: hover panel 

change table

<img width="1200" height="158" alt="change_data_table" src="https://github.com/user-attachments/assets/d84827d1-3feb-411f-9852-0f8dd0a6e89a" />

figure x: change 

first half rules showed 

<img width="1200" height="412" alt="showing_rules" src="https://github.com/user-attachments/assets/28d7be68-c1c9-4f74-9bf7-6e6d89b24820" />

rules removing data
<img width="613" height="233" alt="dayzoom_centerday15" src="https://github.com/user-attachments/assets/2a3a1f01-1019-4773-ac99-30e9f66a1d8c" />
<img width="200" height="30" alt="dwldpng" src="https://github.com/user-attachments/assets/8a0899eb-f4f4-40e4-ac6c-29077c6ae066" />

<img width="441" height="86" alt="changelog" src="https://github.com/user-attachments/assets/69c69242-4aa9-4000-abd6-3a77304b1d95" />
<img width="133" height="32" alt="box_icon" src="https://github.com/user-attachments/assets/aaad6611-caac-4233-9ab1-8902b155dea5" />


<img width="1200" height="408" alt="not_showing_rules" src="https://github.com/user-attachments/assets/14e9463d-a555-4834-ba25-66a5cd300464" />

<img width="131" height="27" alt="lasso_icon" src="https://github.com/user-attachments/assets/7147652f-a4a4-4302-84ba-350b1ad7b043" />

<img width="1200" height="779" alt="rm_rules_zoom" src="https://github.com/user-attachments/assets/0b9b1c2f-dc80-4aca-bdad-d9af6a3525d1" />

figurex: zoomed in removal of rules rh
<img width="960" height="281" alt="qcreload_temp_wspd_wdir" src="https://github.com/user-attachments/assets/cc128bd7-7afe-49f4-b56a-15110aabc09b" />
<img width="612" height="246" alt="plotly_markersize2" src="https://github.com/user-attachments/assets/34493f2a-d1aa-4716-95e0-65df3321d2e5" />
<img width="609" height="234" alt="plotly_markersize16" src="https://github.com/user-attachments/assets/89314b96-c7fc-4a68-981f-08a245eb0cb9" />

