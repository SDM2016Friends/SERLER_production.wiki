### Clone
Get source from remote repository on Github to local computer : git clone remote_repo local_directory

`git clone https://github.com/SDM2016Friends/SERLER_production.git Sprint1BasicSearch`
### Make branch
Make new branch, BasicSearch under Sprint1 branch

    git checkout Sprint1
    git checkout -b BasicSearch Sprint1

### Remove files in modified list
If you do not want to update file to github,
```
new file:   ../.DS_Store
new file:   screen1.PNG
new file:   screen2.PNG
```
do not want update DS_Store

`git reset HEAD ../.DS_Store`
