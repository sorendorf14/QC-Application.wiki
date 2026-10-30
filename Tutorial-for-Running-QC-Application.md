This wiki page will detail how to run the quality control application. This page assumes that you have already completed steps # - # in the tutorial. If you have not already gone through these tutorials, please go to the following wiki pages. 


# Running QC Application 

In terminal, activate the virtual environment if it is not already activated, where `myenv` is your virtual environment. If you do not have a virtual environment set up, see wiki page ##########. 

Using conda:

`conda activate myenv`

Using pip:

`source venv/bin/activate`

`python3.x -m venv myenv`

If you haven't changed file paths in `cal_file_setup.py` and `filenames.csv`, change them following the instructions in wiki page ~!!!!~~!E@#. 

Once you activate the environment and ensure the directories are correct, type the following in the terminal

`python run_all_qc.py`

If the code begins to run successfully, an input prompt should appear on the screen asking you to enter the station name. Enter the station name to match the value within `id.dat`. There will be a variety of prompts depending on the answers for the prompts. The standard prompts will next you will input the numeric station ID (e.g., 08901, 99601), the month (MM), and the year (YYYY). 

<img width="568" height="157" alt="Screenshot 2026-10-26 at 11 58 14" src="https://github.com/user-attachments/assets/ed2164ed-ead1-4d3c-b06b-4d5929f6a50c" />

Next, the input will ask if you want to plot the end of the previous month (prev), the beginning of the next month (next), both, or neither (none). This will plot the last three days of the previous month (if you select prev or both), or the beginning three days of the next month (if you select next or both). This is done to check the ends of the months to make sure that there is consistency between the months. Make sure that you have a `*.r` and `*.10` file, a `*.csv` if using the tall tower QC, or a `*raw.txt` file if you are reloading the data for the previous/next months located in the proper directory. Make sure the directories are correct in run_all_qc.py when you are editing the file paths. If you made edits to the code to input different files that match yours, make sure you have those files for the previous/next months. 

<img width="441" height="86" alt="changelog" src="https://github.com/user-attachments/assets/d5263e20-eb9d-4e06-8a04-544c1ebe6515" />



running reload

After all the prompts are entered, the terminal will look like the following if you successfully ran the code. If there is an error, look to the troubleshooting section for further help.

running tall tower 

running reload tall tower 

If you enter a Tall Tower station ID, the next prompt will ask if you want to create a `.r` and a `.10` file. This will run a separate code that outputs a standard `.r` and `.10` file, a `.csv` file with all the data, and a `.r` file with all the data. If you are QCing this for the first time, you will need to create the files (type _yes_). If you already created these files and are happy with them, you do not need to recreate them (type _no_)


Copy the URL listed in the terminal (look at the red box below). Mine reads [http://127.0.0.1:8871/](http://127.0.0.1:8897/). Open an internet window (does not need to be connected to WiFi) and paste the URL. The beginning of the link will be the same every time ([http://127.0.0.1:](http://127.0.0.1:8897/)), but the port number (8871) will change depending on the code or if you change the port number (e.g., [http://127.0.0.1:8867/](http://127.0.0.1:8897/))


There are further instructions on how to use the app below. When you are finished with the app, navigate to the terminal/PowerShell Prompt window and press `Ctrl` and `C` at the same time. This will properly close the app and you will be able to type in the terminal window. 


wind direction removal removes wind speed and vice versa
<img width="371" height="70" alt="terminal_input" src="https://github.com/user-attachments/assets/226cd657-d2b6-450f-8187-a15c5077a603" />

<img width="603" height="183" alt="nextmonth_qx" src="https://github.com/user-attachments/assets/a2f36d57-0a6c-4175-9bc6-557013aec8e8" />
<img width="609" height="186" alt="prevmonth_qc" src="https://github.com/user-attachments/assets/7019acac-d56b-4fcc-9b10-c99c31c97251" />

temperature removal removes delta T and vice versa
<img width="604" height="186" alt="bothmonths_QC" src="https://github.com/user-attachments/assets/892fd773-60e5-41d6-9354-f63bc96e55a5" />

http://127.0.0.1:8871/

<img width="285" height="87" alt="dash_output_terminal" src="https://github.com/user-attachments/assets/0359d70a-e9cc-483b-b170-74ad13715a46" />
<img width="610" height="249" alt="paneltemp_temp_example" src="https://github.com/user-attachments/assets/d9acfeff-91c1-4ef8-8a0c-42c0609f88b9" />


If you have used IDL for QCing before, the raw files that were output by IDL can still be reloaded in this app!

<img width="953" height="291" alt="qcreload_prestemp" src="https://github.com/user-attachments/assets/993addc3-3e7a-41c7-ab98-de2482bffd46" />
<img width="960" height="281" alt="qcreload_temp_wspd_wdir" src="https://github.com/user-attachments/assets/be35b4bf-8cff-42c4-b0cc-d48e1d26ed91" />

