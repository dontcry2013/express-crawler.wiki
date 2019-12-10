# Git Commands

***

## Menu
  * [Git branch](#git-branch)
  * Git remote
  * Git pull
  * [Git cherry-pick](#git-cherry-pick)
  * Pull Request

## Git branch
``` 
 # create a new branch
 git branch new-branch-name

 # Switch to new branch
 git checkout new-branch-name
 
 # connect branch to upstream
 git branch -u upstream/master
 
 # Check branch
 git branch -avv
```
![git branch](https://raw.githubusercontent.com/dontcry2013/express-crawler/master/public/img/git-branch.png)


## Git pull from remote master
1. One local branch
``` shell
# add remote pool 
git remote add remote-pool-name remote-pool-url
example: git remote add donctry https://github.com/dontcry2013/express-crawler.git  

# Check the connection of branch and remote
git branch -avv 

# Pull remote package and merge
git pull upstream master
or
# download from remote pool
git fetch upstream 
# merge remote into local
git merge 

# Check log information
git log 
# Check status
git status 
```

2. Two branches
```
# Check the connection of branch and remote
git branch -avv 

# Switch to the branch which follow upstream
git checkout branch-name

# pull content from upstream to local branch
git pull upstream master

# Synchronize two local branches, master and dontcry
git checkout master
git merge dontcry
git log
```

## Pull request with specific commits
1. For follower
```
# Push file into cache
git add . 

# add commit
git commit -m 'commit by yourself' 

# push to own remote
git push origin master

# Switch to the branch that follows upstream
git checkout branch-name 

# merge two branches: master and dontcry
git merge master 

# push to upstream master
git push upstream master

git log
```

```
vim index.js(file name) # Edit file 
npm -v # Check the version of the npm
npm install #  Install packages
npm install eslint # Install eslint to check code format
npm run test # Check code format
npm run go # Check code format. 'go' and 'test' in package.json, "test":"eslint index.js", "go":"node index.js"
```
## Git remote
![git remote](https://github.com/dontcry2013/express-crawler/blob/master/public/img/git-remote.png?raw=true)
```
# Check remote pool
git remote -v 
```
## Git cherry-pick
### Background
We cannot perform actions on GitHub UI to select commit. We can use the cherry-pick operation when we want to select a specific commit. It takes a single commit for a branch and introduces it as a new commit to your current branch. This allows us to implement commit specific commits.
### Usage
The following operations are performed under local branches such as master/dev
![1](https://github.com/dontcry2013/express-crawler/blob/master/public/img/1.png?raw=true)
``` 
git status 
# Check the workspace status by doing this after making changes to the file
```
![2](https://github.com/dontcry2013/express-crawler/blob/master/public/img/2.png?raw=true)
```
git commit –am ’description of the modified’ 
# Add&commit, adding a brief description of the changes
```
![3](https://github.com/dontcry2013/express-crawler/blob/master/public/img/3.png?raw=true)
```
git log 
# Look at the version history of the current branch, determine the commit record you want to commit, and copy its version ID
```
![4](https://github.com/dontcry2013/express-crawler/blob/master/public/img/4.png?raw=true)
```
git status 
# Check the workspace status again to make sure all changes have been committed
```
![5](https://github.com/dontcry2013/express-crawler/blob/master/public/img/5.png?raw=true)
```
git checkout -b newbranch dontcry/master 
# Create a new branch and go to that branch and its remote is the remote you want to commit to (check existing remote with git remote -- v)
```
![6](https://github.com/dontcry2013/express-crawler/blob/master/public/img/6.png?raw=true)
```
git cherry-pick version ID 
# (At this point, due to the different contents on the two branches, the merge is required. Git status can be used to view the files that need to be merged.)
```
![7](https://github.com/dontcry2013/express-crawler/blob/master/public/img/7.png?raw=true)
```
git add .
git commit -m 'add data into database' 
# Submit to the repository with a brief description of the changes
```
![8](https://github.com/dontcry2013/express-crawler/blob/master/public/img/8.png?raw=true)
```
git push -u origin upstream 
# Push to the remote
```
![9](https://github.com/dontcry2013/express-crawler/blob/master/public/img/9.png?raw=true)
The browser opens GitHub and a prompt appears
![10](https://github.com/dontcry2013/express-crawler/blob/master/public/img/10.png?raw=true)
Click Compare & pull request. At this point, we notice that only one commit exists, and then click Create pull request to complete the commit
![11](https://github.com/dontcry2013/express-crawler/blob/master/public/img/11.png?raw=true)

