In `filenames.csv` change the file paths of `base_path` (ignoring the header, row 1) to a generic base path to where all the input and output files are located and change the paths of the code files (rows 2-7) to where they are located on your computer. More details from this are in the [File Organization wiki page](https://github.com/sorendorf14/QC-Application/wiki/File-Organization). 

Change the file path in line 24 in `cal_file_setup.py` to where `filenames.csv` is located.

There are examples of input files from AMRDC's AWS that the code is built off of located in the [input files]() folder. The code is set up to read in this format. Make sure to have input files in the same file format and file naming scheme if you are not altering the code to match your files. 

After all of your input files are set up, `cal_file_setup.py` and `filenames.csv` are changed to reflect your directories and setup, you are now ready to run the code!

If you do not already have the virtual environment set up, follow the instructions  
