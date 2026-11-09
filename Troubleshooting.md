ADD PHOTOS
Troubleshooting:
ModuleNotFoundError
Look to step 10. It is likely that your environment is not properly activated. 
Make sure you activated your virtual environment by typing 
conda activate myenv
Where myenv is the name of you IDL virtual environment you set up previously (steps 2-8). Step 10 goes over how to find the name of your virtual environment if you do not know it. 


Answer 1: Close this webpage (not jupyter lab, just the pop up webpage) and re-run the code. 



Issue 2: Error message under the code block that says: 

This happens if the code is not closed properly and/or the computer hasn’t been shut down between running the code. 

Answer 2: In the last line of code, change “port” (red square)  to a different number between 8800-8899:

Issue 3: Callback error updating ..download-pdf.children

Look at the full error and see if at the end of the full error it reads “Type Error: can only concatenate str (not “NoneType”) to str.”


Answer 3: You are likely missing a value(s) in an input box somewhere. Check the GUI to see if there is anything missing. 

