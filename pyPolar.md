This wiki describes a collection of python scripts "pyPolar" for processing data for the Polar Low studies in the Arctic Ocean. 

##### Table of Contents  
[Directory structure](#dir)  
[pp core](#ppcore)  
[polar pp](#polarpp)  
[running the tool](#run)  
[The workflow](#workflow)  

<a name="dir"/>

# Directory structure  
Below is the tool's directory structure showing its modularity:  
```
.../pyPolar/  
|- README.rst  
|- LICENSE.md  
|- docs
|    |- images
|          |- .png
|- pp_core.py  
|- polar_pp.py  
|- run.py  
|- setup.py  
|- requirements.txt
|- clean.py  

```

<a name="ppcore"/>

pp core
=======
- `pp_core.py` contain base class `pp_core` where methods necessary to extend the tool's functionality are implemented. 
- To make the tool efficient, `pp_core` utilizes python [generators](https://docs.python.org/3/tutorial/classes.html#generators) to create iterators instead of list types and other data structures which are memory intensive.  
- Examples of possible extensions are: 
  * more data processing algorithms   
  * handling of different file formats,  
  * creation of additional interfaces with other programming languages. 
  * links with other data processing softwares.  
- Currently the base class has the following features:  
  * time-stepping algorithm    
  * read and write .csv files. 
  * progress indicator.  

<a name="polarpp"/>

polar pp
========
- `polar_pp.py` contains instances of `pp_core` and additional functions for collecting files for processing. The `combineFiles1` function defined here make it possible to combine multiple files (currently .csv) into a single file before manipulations. This process is however memory intensive and is not recommended for large files. Instead `combineFiles2` which creates a list of all files in the directory to be passed as an input to the reading method should be used.  
- This file also contains `post_process` class which implements the reading and writing methods of an instance of `pp_core`. This makes it straight forward to call the a single method for `post_process` instance for data reading, manipulation, and writing in a single statement.  

<a name="run"/>

running the tool
=================
- To run the tool, `run.py` script is executed in the terminal, i.e.  

```
  ~$python run.py
 
```
- Before running the script, it is necessary to add the required settings which are mainly the attributes of the base class.  
- The necessary settings include:  
  * file format e.g. 'csv'. 
  * file headers e.g., 'msi', 'date', 'lan', 'lon'...  
  * absolute path of the location of the files to be processed. 
  * files' prefix for selecting files of a given period.  
  * input file name (generated as a list or one large file as described above). 
  * output file name and path. 
- The run script is as descriptive as necessary and looks like below:  

`example run.py`. 

```python
# -*- coding: utf-8 -*-

from polar_pp import pp_process
from polar_pp import combineFiles1, combineFiles2
from polar_pp import countFiles

# Processing .csv files
# Attributes: time interval = 6hrs
#             duration = 30+ hrs

# Call the PP processing routine
pp = pp_process()

# a) Set the attributes:

# file format
pp.frmt = 'csv'

# file header
pp.header = 'mmsi', 'date_time_utc', \
            'lon', 'lat', 'sog', 'cog', \
            'true_heading', 'nav_status', 'message_nr'

# Path for the raw data files
fpath = '/Volumes/IBES_LynchLab/AIS/2011/20110101-20110601/'

# Prefix for selecting files of a particular period
prefix = 'ais_20110101'  # a file name can be specified e.g. 'ais_20110101.csv'

# Output file name
fOut = 'pp_'+prefix+'.'+pp.frmt  # if a complete file name is selected above,
                             # then just add the prefix e.g. fOut='pp_'+prefix

# count the files available for processing
availFiles = countFiles(fpath, pp.frmt)
print('-'*3+'number of files: {}'.format(availFiles))

# If there are few files for processing,
# they can be combined to a single file
# by calling 'combineFiles1', otherwise
# create a list of files using 'combineFiles2'
# before processing.
# 'combineFiles1' is NOT recommended for huge files due
# to memory limitations
files = combineFiles2(fpath, prefix)

# Assign the combined file or the list of files to the input variable
pp.FNIN = files

# Set the output directory + output file name
pp.FNOUT = '/Users/jack/Downloads/ais_test/'+fOut

# b) Call the main PP method "read_write"
# Read, process and write the processed data into a new file
pp.read_write()

```
- It is also possible to make settings in `polar_pp.py` script and run it, however `run.py` is most appropriate as the highest level of execution.  
- Processing a large number of files will require longer run time, however, apparently the script is efficient enough to process AIS data files for a whole year at ago.  

<a name="workflow"/>

The workflow
=============  
1. The first step in the workflow counts the number of files and the size of the generator (or number of rows to be examined in all files). The progress will be shown in the terminal as below: 

[[https://github.com/JackOgaja/pyPolar/blob/master/docs/images/progressStep1_1.png|alt=octocat]] 
  
2. The second step in the workflow __(for the current task)__ selects data at specific time interval and for a given duration of 6 and 30+ hrs respectively. The time interval and duration should are user defined and can be specified in the run script. During this step a progress bar and estimated time left will be shown in the terminal as below.  

[[https://github.com/JackOgaja/pyPolar/blob/master/docs/images/progressb4finish2.png|alt=octocat]] 
  
3. The final step in the workflow for the __current task__ writes the selected data to a new .csv file with the name and path specified in the run script above. When the process is finished, a summary of the execution will appear in the screen as below.  

[[https://github.com/JackOgaja/pyPolar/blob/master/docs/images/progressSummary1.png|alt=octocat]]