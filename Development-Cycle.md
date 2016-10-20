###Cloning or Pulling a Branch
If you have not cloned the repository:  
```
git clone https://github.com/Sethalopod/cs373-idb.git
```
If you have cloned the repository, you need to make sure you have the most updated branch by:
```
git pull origin branchName
```
###Contributing to the Branch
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
If at any point you need to use a new module, make sure to update requirement.txt by:
```Bash
python3 -m pip freeze > requirments.txt
```
Similarly, if you introduce any new files, you need to notify `git` with:
```Bash
git add yourFileName
```
or if there are a bunch of files, then you can try:
```Bash
git add --all
```
when you feel like you made a sizable change, make sure you commit by:
```Bash
git commit -am "Your commit message here"
```
Don't forget to deactivate the virtual environment.
```Bash
deactivate
```
###Pushing to the Branch
After you have made your change and logged your commit messages, you can review them with:
```Bash
git status
git log
```
For a more in-depth overview, including a visualization of your git history, try:
```Bash
gitk
```
Now you know what you have changed, push them to the branch by:
```Bash
git push origin branchName
```
There you go! You have successfully developed a feature in your web applcation! :ghost: