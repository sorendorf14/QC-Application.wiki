

## QC Application Flowchart 

There are a lot of moving parts with this code package. Only a portion of the code are run during the quality control of one month and the portion of code that is used depends on the answers from the input. To better understand the code's workflow and what code is run, a flowchart depicting the process of running the code below with the different options is below.

<img width="900" height="625" alt="qc_workflow" src="https://github.com/user-attachments/assets/7fe20fb7-3fce-4339-ae04-5051701eba86" />

_Figure 1. Flowchart with an explanation of how the different code files interact with each other to run the QC app and what code runs when you select different options for running the code._ 

## File Organization and Naming - `filenames.csv`

Explanation of the file paths and what to change in `filenames.csv`. `filenames.csv` only has two columns: file path variable and file path. You will need to change parts of `filenames.csv` to represent your directories (see note below for more information). The file paths corresponding to input files are defined in `run_qc_all.py`. The output files are assigned in the code where the bulk of the QC process occurs which changes depending on your inputs (e.g., `get_data.py`). More information on what the files correspond to is located in the readme files of input and output file directories and the code directory depending on what the files are.

 The table lists what the file path variable name is in `filenames.csv`, gives a short explanation of what the file is, and an example path with the parts needing to be altered for your directories bolded and italicized. The example path is the exact path that is located in `filenames.csv`. For the paths that are not direct paths to code, they usually use the base_path + example path. Additionally, file paths or names that include `%s` represent a placeholder in the python code with the variable listed in the description. You do NOT have to change anything in these paths (unless you want to change the file name)! The variables are all assigned with the input you are prompted with when running the code or assigned in the code. The variables that are used are as follows:

* **name** - station name with no spaces from `id.dat` 
* **short_name** - lowercase version of abbreviated station name from `id.dat`
* **argos_id** - station ID from input) 
* **month** - QC month in MM format from input
* **year** - QC year in YYYY format from input
* **year_abv** - abbreviated QC year with last two values of year in YY format

**IMPORTANT: Please change bolded and italicized sections of the file paths to your directories (rows 1-7). Also, please create folders to match the output data into the folders (e.g., _raw_,_q10_).** If you have already used the IDL program to QC AWS data, you likely already have them, so you do not need to recreate them (unless you are placing this in a different directory). Make sure you **do not** add quotes around the file paths.

| File Path Variable Name  | Explanation | Example Path |
| ------------- | ------------- | ------------- |
| base_path | The base file path for your files and data. Unless otherwise noted, it is the base path for all input and output files.| **_/Users/username/YYYY/_** |
| id.dat | File path to station information file including station name, station ID, abbreviated name (AKA short name), latitude, longitude, and elevation. It is in a .csv format. | **_/Users/username/_** id.dat |
| std_run_py_path | Path to python code that runs `get_data.py` (standard AWS QC code). | **_/Users/username/_** get_data.py |
| std_run_reload_path | Path to python code that runs `reload_raw_get_data.py` (reload previously QC’ed data AWS QC code). | **_/Users/username/_** reload_raw_get_data.py |
| dotr_path | Path to the .r file that is being read in (input file) to display the data for the current month you are QCing | `%s%s%s.r` where `%s` corresponds to: `%(argos_id, month, year_abv)` |
| dot10_path | Path to the .10 file that is being read in (input file) to display the data for current month | `%s%s%s.10` where `%s` correspond to `%(argos_id,month,year_abv)` |
| raw_dotr_path | Path to the raw file that is being read in (input file) to display the data for the current month you are QCing that has previously been QC’ed. *** NOTE: If you have previously used IDL for QC’ing data, you will have the folder set up already. If not, you can edit the folders highlighted or set up folders to match this. This is relevant for all QC’ed files. *** | `raw/%s%s%sraw.txt` where `%s` corresponds to: `%(short_name,year,month)` |
| raw_output_path | Path to the raw file that is output when saving QC’ed data. It records the QC changes for when the code is being re-run (output file)  | `raw/%s%s%sraw.txt` where `%s` corresponds to: `%(short_name,year,month)` |
| q3h_output_path | Path to the three hourly QC’ed file (output file, data at top of every three hours) of standard meteorological variables. | `q3h/%s%s%sq3h.txt` where `%s` corresponds to: `%(short_name,year,month)` |
| q1h_output_path | Path to the hourly QC’ed file (output file, data at top of the hour) of standard meteorological variables. | `q1h/%s%s%sq1h.txt` where `%s` corresponds to: `%(short_name,year,month)` |
| q10_output_path | Path to the 10-minute QC’ed file (output file, 10-min data) of standard meteorological variables. | `q10/%s%s%sq10.txt` where `%s` corresponds to: `%(short_name,year,month)` |
| dat_output_path | Path to the .dat file that is created from QC’ed data (output file, 3-hr data) | `dat/%s%s%s.dat` where `%s` corresponds to: `%(short_name,year,month)` |
| change_log_output_path | Path to .csv file that saves a record for all changes made while QCing the data. | `%s%s%s_change_log.csv` where `%s` corresponds to: `%(argos_id,month,year_abv)`. This will be saved in whatever directory internet downloads are automatically saved in. |
| qc_csv_output_path | Path to .csv file that saves all QC records and datafiles in a more succinct way than the raw file. | `%s%s%s_qc_output.csv` where `%s` corresponds to: `%(argos_id,month,year_abv)`. This will be saved in whatever directory internet downloads are automatically saved in. |
| tt_run_py_path | Path to python code that runs `get_data_TT.py` (tall tower AWS QC code). | **_/Users/username/_** get_data_TT.py |
| tt_run_reload_py_path | Path to python code that runs `reload_raw_get_data_TT.py` (reload previously QC’ed data AWS QC code). | **_/Users/username/_** reload_raw_get_data_TT.py |
| tt_create_dotr_py_path | Path to python code that runs `tt_create_dotr_dot10.py` (create csv, standard .r, and all .r file from daily text files for tall tower).  | **_/Users/username/_** tt_create_dotr_dot10.py |
| tt_all_dotr_path | Path to the .r file that is being created (output file) to reformat in .r format, but for all levels and standard meteorological variables. | `%s%s%s_all.r` where `%s` corresponds to:  `%(argos_id,month,year_abv)` |
| tt_files | Path to the .txt files that are being read in (input file) to create .r and .csv files the data for the current month you are QCing. | `%s.%s%s` where `%s` corresponds to: `%(name, year, month)` |
| tt_csv_input_path | Path to the .csv file that is being read in (input file) to display the data for the current month you are QCing. | `%s%s%s.csv` where `%s` corresponds to: `%(argos_id,month,year_abv)` |
| tt_csv_output_path | Path to the .csv file that is created from daily text files in (output file). | %s%s%s.csv where %s corresponds to:  `%(argos_id,month,year_abv)` |
| tt_dat_all_output_path | Path to the .dat file that is created from QC’ed data (output file, 3-hr data) with all QC’ed variables at all levels. | `dat/%s%s%s_all.dat` where `%s` corresponds to: `%(short_name,year,month)` |
| tt_q10_all_output_path | Path to the 10-minute QC’ed file (output file, 10-min data) with all QC’ed variables at all levels. | `q10/%s%s%sq10_all.txt` where `%s` corresponds to: `%(short_name,year,month)` |
| tt_q1h_all_output_path | Path to the hourly QC’ed file (output file, data at top of the hour) with all QC’ed variables at all levels. | `q1h/%s%s%sq1h_all.txt` where `%s` corresponds to: `%(short_name,year,month)` |
| tt_q3h_all_output_path | Path to the three hourly QC’ed file (output file, data at top of every three hours) with all QC’ed variables at all levels. | `q3h/%s%s%sq3h_all.txt` where `%s` corresponds to: `%(short_name,year,month)`|

# Setting up files for running the QC code

In `filenames.csv` change the file paths of `base_path` (row 1) to a generic base path to where all the input files are located and change the paths of the code files (rows 2-7) to where they are located on your computer. See above for more details. 

Change the file path in **line 24** in `cal_file_setup.py` to where `filenames.csv` is located.

There are examples of input files from AMRDC's AWS that the code is built off of located in the [input files](https://github.com/sorendorf14/QC-Application/tree/main/input_files) folder. There is more information about the files in the folder's readme. The code is set up to read in this format. Make sure to have input files in the same file format and file naming scheme if you are not altering the code to match your files. Missing data are represented by values of 444.0.

After all of your input files are set up and `cal_file_setup.py` and `filenames.csv` are changed to reflect your directories and setup, you are now ready to run the code!