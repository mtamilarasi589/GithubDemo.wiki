# Git Commands
## Basic Commands
cd F:
mkdir DevopsDemo
cd DevopsDemo
git clone https://github.com/mtamilarasi589/GithubDemo.git
cd GithubDemo
git config --global user.name "Tamilarasi"
git config --global user.email "mtamilarasi589@gmail.com"
ls
ls -a
git status
git log

# From Local Repository to Remote Repository
## Branching and Merging
git branch
git branch b1
git checkout b1
git add .
git commit -m "updation details"


## For adding new local repository to github remote repository,
git push --set-upstream origin b1   
git push -u origin b1    
git merge main
git pull
