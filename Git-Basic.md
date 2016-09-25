### Clone
Get source from remote repository on Github to local computer : git clone remote_repo local_directory

`git clone https://github.com/SDM2016Friends/SERLER_production.git Sprint1BasicSearch`

### Show branch list
    git branch -a

### change to branch
    git checkout branchname
 
### Make branch
Make new branch, BasicSearch under Sprint1 branch

    git checkout Sprint1
    git checkout -b BasicSearch Sprint1

### Check Status and Update files to Branch github
    git status
    git add path/filename path/filename
    git commit -m "Ininital update"
    git push origin branchname 

### Remove files in modified list
If you do not want to update file to github,
```
new file:   ../.DS_Store
new file:   screen1.PNG
new file:   screen2.PNG
```
do not want update DS_Store

`git reset HEAD ../.DS_Store`


### Referecne Cite
https://www.atlassian.com/git/tutorials/what-is-version-control
