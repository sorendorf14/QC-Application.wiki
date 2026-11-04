The overall setup of the tall tower version of the QC app is the same as the standard version. However, since there are multiple instruments at different levels on AMRDC's tall towers, the option to plot all variables at all levels is available for tall tower. This wiki will mainly be discussing the differences in the GUI of the tall tower app. 

<img width="603" height="335" alt="tt_entireapp_zoomout" src="https://github.com/user-attachments/assets/0806d52b-afde-4764-8dc3-ca1fd4587527" />


<img width="738" height="38" alt="tt_changelog" src="https://github.com/user-attachments/assets/918650df-191a-46f4-b139-f33a3fb75939" />

_Fig: example change log_

<img width="586" height="62" alt="tt_hover_panel" src="https://github.com/user-attachments/assets/610a4d32-6bb8-4ef7-9b9a-0621adaa776f" />

_Fig: hoverpanel_

<img width="612" height="183" alt="tt_temp_alllevel" src="https://github.com/user-attachments/assets/9558c6c0-7027-4edb-9e9d-cf6831c55c44" />

<img width="961" height="319" alt="temp_pres_wspd_wdir_1m_elj" src="https://github.com/user-attachments/assets/c56f3232-0427-4ea3-80b3-a05224e52299" />

_Fig: all levels temperature_

<img width="523" height="130" alt="tt_topapp_var_level" src="https://github.com/user-attachments/assets/91f90afb-7798-4c86-9013-70025a0fa60c" />

_Fig: top of app w var levels_

<img width="618" height="316" alt="tt_toppanel" src="https://github.com/user-attachments/assets/6026474e-92db-4b72-93ce-f7a5daa80907" />

_Fig: top of app _

<img width="577" height="218" alt="Screenshot 2026-11-02 at 14 51 54" src="https://github.com/user-attachments/assets/f6b330a0-85fd-47cd-96c9-621809eb0d87" />

<img width="961" height="321" alt="elj_alltemp_zoom_marker" src="https://github.com/user-attachments/assets/f5e8e5ef-b1ba-44aa-8e3c-2fc19f3550ab" />

_Fig: zoomed in version of temeprature w all the levels to see how they all look on top of eachother_
<img width="953" height="267" alt="elj_alltemp" src="https://github.com/user-attachments/assets/f6720561-9540-4540-ad25-7a166ae821de" />

_Fig: std  view temeprature w all the levels to see how they all look on top of eachother_

<img width="954" height="308" alt="elj_rh_alllevels" src="https://github.com/user-attachments/assets/49608c89-f517-4878-a9af-f4aa2ef87cde" />

_Fig: all rh levels bc only 4 levels_

<img width="4400" height="2878" alt="elj_temp_pres_rules_on_off" src="https://github.com/user-attachments/assets/d9d80bbe-dae8-4c84-b524-7be8523c014b" />

_Fig: image before nd after with the rules turned on and off_

<img width="556" height="229" alt="tt_inputdata_notamrdcapp_missingdata" src="https://github.com/user-attachments/assets/540bd128-18bd-42df-ac40-d9d8ee3605b0" />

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