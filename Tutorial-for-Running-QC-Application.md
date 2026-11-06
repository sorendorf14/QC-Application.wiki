This wiki page will detail how to run the quality control application. This page assumes that you have already completed steps [1](https://github.com/sorendorf14/QC-Application/wiki/File-Organization-and-Setup) and [2](https://github.com/sorendorf14/QC-Application/wiki/Tutorial-for-Setting-Up-Virtual-Environment-and-Required-Dependencies) in the tutorial. If you have not already gone through these tutorials, please go to the following wiki pages. This should be step 3 in the tutorial if you are following in order. This will go over how to run the standard AWS code, the tall tower version of the AWS code, and reloading previously QC'ed data.

# Running QC Application 

In terminal, activate the virtual environment if it is not already activated, where `myenv` is your virtual environment. If you do not have a virtual environment set up, see wiki page for setting up a [virtual environment](https://github.com/sorendorf14/QC-Application/wiki/Tutorial-for-Setting-Up-Virtual-Environment-and-Required-Dependencies). 

Using conda:

`conda activate myenv`

Using pip:

`source venv/bin/activate`

`python3.x -m venv myenv`

If you haven't changed file paths in `cal_file_setup.py` and `filenames.csv`, change them following the instructions in the file naming and organization [wiki page](https://github.com/sorendorf14/QC-Application/wiki/File-Organization-and-Setup). 

Once you activate the environment and ensure the directories are correct, type the following in the terminal

`python run_all_qc.py`

If the code begins to run successfully, an input prompt should appear on the screen asking you to enter the station name. Enter the station name to match the value within `id.dat`. There will be a variety of prompts depending on the answers for the prompts. The standard prompts will next you will input the numeric station ID (e.g., 08901, 99601), the month (MM), and the year (YYYY). 

<img width="800" height="153" alt="topinput" src="https://github.com/user-attachments/assets/41e48f10-f927-436c-8ccf-3dc23715a529" />

Next, the input will ask if you want to plot the end of the previous month (prev), the beginning of the next month (next), both, or neither (none). This will plot the last three days of the previous month (if you select prev or both), or the beginning three days of the next month (if you select next or both). This is done to check the ends of the months to make sure that there is consistency between the months. Make sure that you have a `*.r` and `*.10` file, a `*.csv` (if using the tall tower QC), or a `*raw.txt` (if you are reloading the data) for the previous/next months located in the proper directory. Make sure the directories are correct in `run_all_qc.py` when you are editing the file paths. If you made edits to the code to input different files that match yours, make sure you have those files for the previous/next months and they match in both `filenames.csv` and the code. 

Examples of what the input would look like for plotting the previous month, next month, or both months of the terminal (respectively): 

<img width="800" height="78" alt="inputdata_prevmonth" src="https://github.com/user-attachments/assets/73d86b2f-7241-4973-8f14-38187d381ded" />
<img width="800" height="78" alt="inputinfo_next" src="https://github.com/user-attachments/assets/c116c372-bfeb-455b-9deb-1ec04fc77851" />

<img width="800" height="78" alt="inputdata_both" src="https://github.com/user-attachments/assets/0d785156-2529-4584-be74-905aee15c1d7" />


When you input all information, the following image should be similar to what the terminal input should look like. **NOTE: This is for the standard AWS QC version of the app.**

<img width="800" height="151" alt="terminal_input" src="https://github.com/user-attachments/assets/4c62a83f-18a8-4b92-adf1-6ef1e620599b" />

If you do not have the station name entered correctly or it is not listed in the `id.dat` file, there are additional input requests for latitude, longitude, and elevation (meters) as demonstrated in the following figure:

<img width="800" height="207" alt="inputdata_missingstninfo" src="https://github.com/user-attachments/assets/a0dfdce9-f49c-474f-a5d1-f8b2c94867fd" />

If you are reloading previously QC'ed data, there is one extra input for the abbreviated station name (lowercase):

<img width="800" height="93" alt="inputdata_reload" src="https://github.com/user-attachments/assets/d265c7bc-7622-4958-8e25-e8248e4cd7a1" />

**NOTE: If you have used IDL for QCing before, the raw files that were output by IDL can still be reloaded in this app! The IDL raw output files have the same file naming as this app's raw output files.**

If you are QCing a tall tower station, there is one extra input asking if you need to create `*.r`, `*.10`, and `*.csv` files by run the `tt_create_dotr_dot10.py` code. If you are QCing this for the first time, you will need to create the files (type _yes_). If you already created these files and are happy with them, you do not need to recreate them (type _no_). If you are reloading previously QC'ed tall tower data, you run this the same as the standard AWS reload. After all the prompts are entered, the terminal will look like the following if you successfully ran the code:

<img width="1200" height="316" alt="inputbox_redbox" src="https://github.com/user-attachments/assets/e6ee614b-70dd-4c27-9ec7-332554bc016f" />


Copy the URL listed in the terminal (look at the red box below). Mine reads [http://127.0.0.1:8871/](http://127.0.0.1:8897/). Open an internet window (does not need to be connected to WiFi) and paste the URL. The beginning of the link will be the same every time ([http://127.0.0.1:](http://127.0.0.1:8897/)), but the port number (8871) will change depending on the code or if you change the port number (one of the last lines in the `get_data.py` code types; e.g., [http://127.0.0.1:8867/](http://127.0.0.1:8897/)). **If there is an error, look to the troubleshooting section for further help.**

The page should like the following screenshot. I will be referring to the external part of the code that opens in the internet browser as the GUI (graphical user interface). 

<img width="960" height="468" alt="std_opening_app" src="https://github.com/user-attachments/assets/a4ec4b8f-c326-4ea1-bd0d-4eb2e3af69ce" />

_Fig #: the image of the GUI when opening _

If it does not load and look similar Fig #., please see the [troubleshooting]() wiki to try and solve any issues. Unless changes are made to the code, both temperature and pressure will automatically be opened. 

A zoomed out figure of the GUI is below showing more parts of the code. A detailed explanation of each part of the standard AWS GUI and how to move around the app is in the [QC app GUI overview wiki](). Detailed information about the tall tower version of the code and GUI is detailed in the [tall tower gui overview wiki](). Information on how to remove data is located in [remove data wiki ]().

<img width="960" height="474" alt="zoomout" src="https://github.com/user-attachments/assets/5903a0a1-478e-4b4f-8045-8ab4788e8f8a" />

_Fig #: zoomed out version of the GUI which allows you to see the most relevant parts of the app (most important?) _

It is possible to close your computer and open it again for QCing on this app, but if the code is stopped in the terminal, your computer shuts down, or there is another issue I recommend saving the data before you stop just in case. 
When you are finished with the app, navigate to the terminal/PowerShell Prompt window and press `Ctrl` and `C` at the same time. This will properly close the app and you will be able to type in the terminal window. If you close the terminal window, you will have to follow all of these instructions again - you need to activate the virtual environment each time you open a new terminal window or deactivate the environment! You can deactivate the virtual environment by typing `conda deactivate`.



