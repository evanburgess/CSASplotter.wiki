Steps to get this going.  

First you need to download [anaconda for python 3.7 here](https://www.anaconda.com/download/#windows) and install this software.  Then on the comandline you may need to install pandas which on the commandline is `conda install pandas`.  Pretty simple, and may not be necessary.

Next, download this repository by using the green button on the [repository page](https://github.com/evanburgess/CSASplotter) or just [click here](https://github.com/evanburgess/CSASplotter/archive/master.zip).  

You will need to save your database password not in the python file but as [an environment variable](https://www.computerhope.com/issues/ch000549.htm) (for security).  Call the variable CSAS_DB_PASSWORD.

Go through all of the files in the `stationsinfo` directory and then read through the `upload_dats.py` python file.  I have commented where you will need to change things.  If I don't suggest changing lines of code, best off don't mess with them even if errors come up.  If errors come up that don't make sense just let me know. Mostly you will need to look at stuff at the very top and bottom of the file.  There are some quirky things with PCs and path names since pcs use backslashes and unix using forward slashes. So be vigilant for those issues.

Once that is ready to go you can type `python upload_dats.py` on the commandline to run it or test it.  This will just run indefinately and upload on an hourly basis.  Lets try this for awhile and then look at the database and make sure all is working.  Looking at the printed output or the log files will let you know if all is working. Looking at the database will obviously show you too!

Once we have the database being populated correctly next step is the graphs, that should be pretty quick I hope!