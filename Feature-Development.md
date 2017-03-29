### Cloning a Repository
To begin, we need to clone the repository (either you have already or just freshly created):
```Bash
git clone https://github.com/username/project.git
```
This will create a folder with the same name as your project at your current working directory. 
Then we need to go into the project folder.
```Bash
cd path/to/project
```
### Creating a Branch
Since we are developing a new feature for our application, we need to create a branch by:
```Bash
git checkout -B yourBranchName
```
The `-B` flag signals git to make a new branch named `yourBranchName` and check it out. The previous line is equivalent to doing:
```Bash
git branch yourBranchName
git checkout yourBranchName
```
You are now on your very own branch!
### Contributing to the Branch
Setup your virtual environment if you haven't already. To install:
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
### Pushing to the Branch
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
### Merging with master
Yay, we created a feature! But it's not in production yet. To do that we need to merge with master but before that we need to make sure master is up to date by:
```Bash
git checkout master
git pull origin master
```
Now we got that sorted, we can merge our branch with master and pushing the merge back up to master by:
```Bash
git merge dev
git push origin master
```
Since this a feature branch, a short-lived pointer to a commit, we should delete it after merging to be keep our working area clean. Delete the remote branch by:
```Bash
git push origin --delete yourBranch
```
There you go! You have successfully developed a feature in your web application! :ghost: