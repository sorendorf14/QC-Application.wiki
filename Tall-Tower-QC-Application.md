The overall setup of the tall tower version of the QC app is the same as the standard version. However, since there are multiple instruments at different levels on AMRDC's tall towers, the option to plot all variables at all levels is available for tall tower. This wiki will mainly be discussing the differences in the GUI of the tall tower app. 

When you open the GUI, you see something like the following if the app ran successfully:

<img width="603" height="335" alt="tt_entireapp_zoomout" src="https://github.com/user-attachments/assets/0806d52b-afde-4764-8dc3-ca1fd4587527" />

The first difference is an additional selection option at the top of the GUI where you select which level you wish to to plot. The 1m temperature is automatically plotted along with pressure (only one level).

<img width="523" height="130" alt="tt_topapp_var_level" src="https://github.com/user-attachments/assets/91f90afb-7798-4c86-9013-70025a0fa60c" />

When you plot multiple levels, each level plots on the same subplot for the variable. 

<img width="953" height="267" alt="elj_alltemp" src="https://github.com/user-attachments/assets/ae2307c5-2ef8-4065-8a52-6c0d9403e0aa" />
<img width="961" height="321" alt="elj_alltemp_zoom_marker" src="https://github.com/user-attachments/assets/cc31ea99-acf1-4836-a0f5-82ab04c527b7" />

The hover panel is the next difference between the standard and tall tower GUI. There are six separate boxes for each level with the values for each variable if there is a sensor at that level.
<img width="586" height="62" alt="tt_hover_panel" src="https://github.com/user-attachments/assets/610a4d32-6bb8-4ef7-9b9a-0621adaa776f" />

When there is a data point selected for removal, if there are multiple levels for each variable, the level of the variable is included in change log:
<img width="738" height="38" alt="tt_changelog" src="https://github.com/user-attachments/assets/918650df-191a-46f4-b139-f33a3fb75939" />

All variables except for voltage and panel temperature have the same color at each level as documented in the table below. Although pressure has one level, it is given the standard/2m colors. The colors selected are standard matplotlib colors: [Color Reference](https://matplotlib.org/stable/gallery/color/named_colors.html). Selecting data has the same color for all plots where QCing is a process (data removal color, dark grey). If there is not an instrument at a specific level (e.g., 2m RH), no plot will appear. 

| Level/Variable | Standard Color | Data Removal Color | Rules Color | Reload QC - Previously Removed Data | 
| ------------- | ------------- | ------------- | ------------- | ------------- |
| 1m | Forest Green | Dark Grey | Orange | Dodger Blue | 
| 2m | Black | Dark Grey | Magenta | Deep Sky Blue |
| 4m | Blue Violet| Dark Grey | Golden Rod| Sea Green| 
| 7m | Brown | Dark Grey | Pale Violet Red| Aquamarine | 
| 15m | Rebecca Purple | Dark Grey | Dark Khaki | Cadet Blue | 
| 30m | Olive Drab | Dark Grey | Coral | Cornflower Blue | 
| Panel Temperature | Dark Sea Green | N/A | N/A | N/A | 
| Voltage | Black | N/A | N/A | N/A |
| Next/Previous Months (all levels) | Light Grey | N/A | N/A | N/A | 

You can see an example of the colors all 1m variables:
<img width="961" height="319" alt="temp_pres_wspd_wdir_1m_elj" src="https://github.com/user-attachments/assets/c56f3232-0427-4ea3-80b3-a05224e52299" />