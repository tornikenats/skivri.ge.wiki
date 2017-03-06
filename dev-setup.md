#How to develop on Skivri.ge
##Requirments
1. Python 3.6
2. VirtualEnv
2. MySQL

###Clone repo
Go to your workspace and `git clone https://github.com/TornikeNatsvlishvili/skivri.ge.git`

###Install Python
Download and install [Python3.6](https://www.python.org/downloads/release/python-360/)

####Install VirtualEnv
`pip install virtualenv`

####Set up VirtualEnv
You must create a virtualenv for each sub-project in skivri.ge: application and scraper.
#####Application sub-project
Go to your cloned skivri.ge repository and enter application folder.
Run `virtualenv env`, this will create a folder within the application folder called env.
To activate the Virtual Env run `source env/bin/activate`. You must be within the application folder.
#####Scraper sub-project
Go to your cloned skivri.ge repository and enter scraper folder.
Run `virtualenv env`, this will create a folder within the scraper folder called env.
To activate the Virtual Env run `source env/bin/activate`. You must be within the scraper folder.

**You cannot have two virtualenvs active in the same shell/cmd.

###Install proper requirements
For each sub-project, activate the virtualenv and run `pip install -r requirements.txt`
This will install all the needed dependencies for each sub project.


TODO
### Set up MySQL
### Run Scraper sub-project
### Run Application sub-project



##Errors
####pip install fails
If you are installing a package at the top level (not within a virtual env) then the install might fail if you don't have the correct privileges. If in *unix run with `sudo`