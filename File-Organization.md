filenames.csv explanation 

maybe a picture on how everything goes 

<img width="900" height="625" alt="qc_workflow" src="https://github.com/user-attachments/assets/7fe20fb7-3fce-4339-ae04-5051701eba86" />

Explanation of the file paths and what to change in `filenames.csv`. **Note: Please change bolded sections of the filepaths to your directories. Please create folders to match the output data into the folders.** 

| File Path Variable Name  | Explanation | Example Path |
| ------------- | ------------- | ------------- |
| base_path | The base file path for your files and data. Unless otherwise noted, it is the base path for all input and output files.| **/Users/username/YYYY/** |
| id.dat | File path to station information file including station name, station ID, abbreviated name (AKA short name), latitude, longitude, and elevation. It is in a .csv format. | **/Users/username/** id.dat |
| std_run_py_path | Path to python code that runs `get_data.py` (standard AWS QC code). | **/Users/username/** get_data.py |
| std_run_reload_path | Path to python code that runs `reload_raw_get_data.py` (reload previously QC’ed data AWS QC code). | **/Users/username/** reload_raw_get_data.py |
| dotr_path | Path to the .r file that is being read in (input file) to display the data for the current month you are QCing | %s%s%s.r where %s corresponds to: % ( argos_id, month, year_abv) |
| dot10_path | Path to the .10 file that is being read in (input file) to display the data for current month | %s%s%s.10 %( argos_id, month, year_abv) |
| raw_dotr_path | Path to the raw file that is being read in (input file) to display the data for the current month you are QCing that has previously been QC’ed. *** NOTE: If you have previously used IDL for QC’ing data, you will have the folder set up already. If not, you can edit the folders highlighted or set up folders to match this. This is relevant for all QC’ed files. *** | raw/%s%s%sraw.txt where %s corresponds to: %(short_name,year,month) |
| raw_output_path | Path to the raw file that is output when saving QC’ed data. It records the QC changes for when the code is being re-run (output file)  | raw/%s%s%sraw.txt where %s corresponds to: %(short_name,year,month) |
| q3h_output_path | Path to the three hourly QC’ed file (output file, data at top of every three hours) of standard meteorological variables. | q3h/%s%s%sq3h.txt where %s corresponds to: %(short_name,year,month) |
| q1h_output_path | Path to the hourly QC’ed file (output file, data at top of the hour) of standard meteorological variables. | q1h/%s%s%sq1h.txt where %s corresponds to: %(short_name,year,month) |
| q10_output_path | Path to the 10-minute QC’ed file (output file, 10-min data) of standard meteorological variables. | q10/%s%s%sq10.txt where %s corresponds to: %(short_name,year,month) |
| dat_output_path | Path to the .dat file that is created from QC’ed data (output file, 3-hr data) | dat/%s%s%s.dat where %s corresponds to: %(short_name,year,month) |
| change_log_output_path | Path to .csv file that saves a record for all changes made while QCing the data. | %s%s%s_change_log.csv where %s corresponds to: %(argos_id,month,year_abv). This will be saved in whatever directory internet downloads are automatically saved in. |
| qc_csv_output_path | Path to .csv file that saves all QC records and datafiles in a more succinct way than the raw file. | %s%s%s_qc_output.csv where %s corresponds to: %(argos_id,month,year_abv). This will be saved in whatever directory internet downloads are automatically saved in. |
| tt_run_py_path | Path to python code that runs `get_data_TT.py` (tall tower AWS QC code). | /Users/username/get_data_TT.py |
| tt_run_reload_py_path | Path to python code that runs `reload_raw_get_data_TT.py` (reload previously QC’ed data AWS QC code). | /Users/username/reload_raw_get_data_TT.py |
| tt_create_dotr_py_path | Path to python code that runs `tt_create_dotr_dot10.py` (create csv, standard .r, and all .r file from daily text files for tall tower).  | /Users/username/tt_create_dotr_dot10.py |
| tt_all_dotr_path | Path to the .r file that is being created (output file) to reformat in .r format, but for all levels and standard meteorological variables. | %s%s%s_all.r where %s corresponds to:  %(argos_id,month,year_abv) |
| tt_files | Path to the .txt files that are being read in (input file) to create .r and .csv files the data for the current month you are QCing. | %s.%s%s where %s corresponds to: %(name, year, month) |
| tt_csv_input_path | Path to the .csv file that is being read in (input file) to display the data for the current month you are QCing. | %s%s%s.csv where %s corresponds to: %(argos_id,month,year_abv) |
| tt_csv_output_path | Path to the .csv file that is created from daily text files in (output file). | %s%s%s.csv where %s corresponds to:  %(argos_id,month,year_abv) |
| tt_dat_all_output_path | Path to the .dat file that is created from QC’ed data (output file, 3-hr data) with all QC’ed variables at all levels. | dat/%s%s%s_all.dat where %s corresponds to: %(short_name,year,month) |
| tt_q10_all_output_path | Path to the 10-minute QC’ed file (output file, 10-min data) with all QC’ed variables at all levels. | q10/%s%s%sq10_all.txt where %s corresponds to: %(short_name,year,month) |
| tt_q1h_all_output_path | Path to the hourly QC’ed file (output file, data at top of the hour) with all QC’ed variables at all levels. | q1h/%s%s%sq1h_all.txt where %s corresponds to: %(short_name,year,month) |
| tt_q3h_all_output_path | Path to the three hourly QC’ed file (output file, data at top of every three hours) with all QC’ed variables at all levels. | q3h/%s%s%sq3h_all.txt where %s corresponds to: %(short_name,year,month)|