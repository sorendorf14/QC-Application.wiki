# Troubleshooting

The majority of issues usually come from incorrect file paths and file formatting, but there are a few that aren't related to those. This wiki will discuss some of the common issues you may come across when running the code and how to resolve them.

## ModuleNotFoundError

There are often popups with a `ModuleNotFoundError` similar to the one below, although the module they are referencing in this picture may not be the one that was output.

<img width="592" height="93" alt="import_error_ts" src="https://github.com/user-attachments/assets/73635ae0-f4ff-44f9-a1d1-2ea83fc83017" />

Look to [virtual environment wiki](https://github.com/sorendorf14/QC-Application/wiki/Tutorial-for-Setting-Up-Virtual-Environment-and-Required-Dependencies). It is likely that your environment is not properly activated or you forgot to install all the required packages. 
Make sure you activated your virtual environment by typing the following before running the code:
 
`conda activate myenv`

Where `myenv` is the name of you QC virtual environment you set up [previously](https://github.com/sorendorf14/QC-Application/wiki/Tutorial-for-Setting-Up-Virtual-Environment-and-Required-Dependencies). If you already have your environment activated, make sure you have all the required modules installed. You can always (re-)install them or install the module that was output in your error.

## Duplicate Callback Outputs Pop-Up

There is an issue with dash that just requires the app to be restarted and that should fix it.  It is usually a pop up on the GUI page with multiple error boxes appearing looking like the following image with the error:

<img width="365" height="398" alt="duplicate_output_ts" src="https://github.com/user-attachments/assets/ea25bf9a-f55d-4d83-841e-b7369b7f83eb" />

This can be solved by closing the GUI tab and restarting the code (`Ctrl-C` in the terminal in use and re-run the code). 


## Duplicate Port Addresses In Use

When there is an error message about an `Address Already In Use` under the code block:

<img width="600" height="100" alt="port_ts" src="https://github.com/user-attachments/assets/595514fd-16ed-4973-ad93-eb8ae19bd77c" />

It usually means that there is a terminal open with the code still running somewhere, the code was not closed properly, and/or the computer hasn’t been shut down between running the code. 

To fix it find the terminal page where the code is running. If you cannot figure out where the code is running, you can solve this by editing some of the code. In the last line of code (relevant version for which method you are using), change the number that `port` is assigned (red outline) to a different number between 8800-8899.

<img width="852" height="160" alt="port_ts_fix" src="https://github.com/user-attachments/assets/76db5725-385f-45e9-8ae5-04e46d61b800" />


## Callback error updating ..download-pdf.children

This shouldn't cause an error in this code, but just in case - look at the full error and see if at the end of the full error it reads: “Type Error: can only concatenate str (not “NoneType”) to str.”

<img width="385" height="405" alt="typeerror_strconcat_ts" src="https://github.com/user-attachments/assets/4470d49f-fbd3-44e0-8b7a-c85b689678a9" />

You are likely missing a value(s) in an input box somewhere. You can fix this by checking the GUI to see if there is anything missing. 


If your issue isn't solved by any of these solutions and/or the problem is different from what has been listed, please reach out in the discussion section or to xxxxxx @wisc.edu for further assistance. 

