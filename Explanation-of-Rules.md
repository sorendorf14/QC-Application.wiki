# Quality Control 'Rules' Methodology

There is color coding within the plots that shows potentially erroneous data based on a set of thresholds for each variable. These have been developed over a series of years based on the AMRDC's AWS program. We have termed these our QC rules of thumb or 'rules'. The rules will automatically be colored in a magenta color (standard code) and a range of red-ish colors (tall tower code, colors listed later in this document). A shorter crash-course on this is in the wiki about [running the QC code](https://github.com/sorendorf14/QC-Application/wiki/Tutorial-for-Running-QC-Application) and the [QC GUI](https://github.com/sorendorf14/QC-Application/wiki/QC-Application-GUI-Explanation-overview) that lists the rules, how to turn the visualization on/off, and the color schemes.

The rules are determined by finding the difference between the previous and next data point. Some variables are marked as potentially erroneous when the difference threshold is met for **BOTH** the previous and next data points, where others are marked if **either** the difference thresholds meet the requirements. These differ based on how easy it is to determine the differences for each variable (taylor/dave check this!!!!!) and will be explicitly noted in the instructions below. If there are missing data for the previous/next data point, the closest data point is interpolated to that data point (e.g., `[ 1, 2, nan, 8, 2]` is interpolated to `[ 1, 2, 2, 8, 2 ]`. For multiple missing data points, only the closest one within one data point is interpolated. This is in both directions -> `[ 1, nan, nan, nan, 2, 4, 5 ]` is interpolated to `[ 1, 1, nan, 2, 2, 4, 5 `]). 
  
### Temperature

Difference between the previous **and** next data point is greater than 2 degrees Celsius (absolute value). Example work through and equations:

Loop through the following list: `[T1, T2, T3, T4, T5, T6]` For this exercise we will be looking at `T3` as the main point. To check if the data need to be removed, the next equations will done to determine the difference between the previous data point and the next data point. 

`Prev_Dif = |T3 - T2|, Next_Dif = |T4 - T3|`

If `Prev_Dif > 2` **AND** `Next_Dif > 2`, mark the data point with a magenta color. 

**NOTE**: The values colored in a magenta color are NOT removed automatically! You have to select the data following (wiki about removing data) to remove it. The raw output file will save which data were removed that were marked as a 'rule' data point and which were not marked as a 'rule.' This is done for the entire series of variables, but there are different thresholds and methods listed in each section. 

### Pressure

Difference between the previous **or** next data point is greater than 1 hectopascal (hPa; absolute value).

### Wind Speed

Difference between the previous **or** next data point is greater than 10 meters per second (absolute value) **OR** there is erroneous wind direction data. When wind direction data are removed, corresponding wind speed data are removed and vice versa. 

### Wind Direction

Difference between the previous **or** next data point is greater than 100 degrees (absolute value) **OR** there is erroneous wind speed data. When wind direction data are removed, corresponding wind speed data are removed and vice versa. 

### RH 

Difference between the previous **and** next data point is greater than 5% (absolute value).

### delta T

Difference between the previous **and** next data point is greater than 4 degrees Celsius (absolute value).

