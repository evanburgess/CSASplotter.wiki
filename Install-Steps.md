Hey Guys,  

So here is the basic layout I have setup so far and we can change this or make it progressively more sophisticated.  For this first step I just want to start uploading data to the database and get all of the dates to be in order etc.

For the code below to work you need to make a few corrections once it is loaded onto your new server.  First for security purposes you'll want to save your password as an environment variable.

Then you'll want to modify this section of code to point to your mysql database instead of my postgres database:

`# CREATING THE CONNECTION TO THE DATABASE FOR MYSQL WILL LOOK MORE LIKE THIS:`

`# engine = create_engine('mysql://jeff:%s@localhost/databasename' % getenv('CSAS_DB_PASSWORD')) `

Next you will want to update the `wkdir` filepath and upload dat files into this directory (eventually we will make a special directory for the dat files.)

We will need to get you set up with python 3 anaconda (discussed in a previous email) and then recreate my python environment with `conda create --name plotter --file requirements.txt`  (requirements.txt is in this repository)

Then we should be just about ready to type:

`python read_station_dats.py SASP 'SASP-Met Station.dat'`

which should upload the dat file to the database.  There is more to chat about but this is just getting started.  After you guys do all that I discussed in those emails we should be in good shape to go to the next steps!
