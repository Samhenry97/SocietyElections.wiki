# Welcome to the Bob Jones University Society Elections Application wiki! 
This is a project by 3 geeks at BJU to create a better voting system in societies than just simply raising hands and counting one by one. With this app, built using Django, we are able to have everyone in the society submit an electronic vote for the candidate and display live results. This wiki will be added to and updated as needed.

## Goals:
* Create an effective voting method for students at the university
* Enable voting from mobile and laptop devices for each student, and manually add votes if needed
* Interface with a database that contains information on the current and future officers
* Eventually use the design for the whole school

## Assumptions:
* To run this program on your computer it is assumed you are on a linux machine or have bash on ubuntu on windows. python 3 should be installed, as well as pip3

## Project requires:
* run `sudo pip3 install django` using bash on ubuntu on windows 
* install postgresql from [here](https://www.postgresql.org/download/)
* run `sudo pip3 install psycopg2` for any errors received when trying to connect to the postgresql database
* edit the ~/.bashrc file (after running `chmod x+wrx .bashrc`) to include the following environment variable export commands:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>`export DATABASE_NAME = "yourdatabase"`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>`export DATABASE_USER = "yourdatabaseusername"`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>`export DATABASE_PASSWORD = "yourdatabasepassword"`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>`export DATABASE_HOST = "yourhost"` (for testing, using 127.0.0.1)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>`export DATABASE_PORT = "yourport"` (postgres usually uses 5432)
* If the previous step does not work, try the ~/.profile file with the same commands, or manually enter these values into either the code or the shell using `DATABASE_NAME = "yourdatabase"` followed by `export DATABASE_NAME`