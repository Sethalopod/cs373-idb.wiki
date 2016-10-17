**Boilerpl8** is a web application for tracking cuisines, recipes, and ingredients. Boilerpl8 aggregates ingredient information and step-by-step instructions, walking you through the full cooking experience.

##Installing Locally
###Cloning or Pulling a branch
If you have not cloned the repository:  
```
git clone https://github.com/Sethalopod/cs373-idb.git
```
If you have cloned the repository, you need to make sure you have the most updated copy by:
```
git pull origin branchname
```
###Start Contributing to the Branch
First, go into the project folder.
```Bash
cd path/to/cs373-idb
```
Then setup your virtual environment if you haven't already. To install:
```Bash
virtualenv -p python3 venv
```
Otherwise, activate the virtual environment with:
```Bash
source ./venv/bin/activate
```
Make sure you are in the virtual environment by checking if you have `(venv)` in front of your terminal line.

Install the required modules by:
```Bash
python3 -m pip install -r requirements.txt
```
Start the flask server with:
```Bash
python3 app/app.py
```
After you add new files and commit your changes, don't forget to deactivate the virtual environment.
```
deactivate
```
##Deploying to Production