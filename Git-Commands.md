
## Table of contents
  * [Git branch](#git-branch)
  * [Git pull from remote master](#Git-pull-from-remote-master)
  * [Pull request with specific commits](#Pull-request-with-specific-commits)
  * [Git remote](#git-remote)
  * [npm](#npm)
  * [Others](#others) 

## Git branch
``` 
 # create a new branch
 git branch new-branch-name

 # Switch to new branch
 git checkout new-branch-name
 
 # connect branch to upstream
 git branch -u upstream/master
```
![](https://github.com/dontcry2013/express-crawler/blob/master/public/img/day9%20create%20branch.PNG?raw=true)

```
 # Check branch
 git branch -avv
```
![git branch](https://raw.githubusercontent.com/dontcry2013/express-crawler/master/public/img/git-branch.png)

``` 
 # Delete branch
 git branch -d branch-name
```


## Git pull from remote master
### 1. One local branch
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

### 2. Two branches
```
# Check the connection of branch and remote
git branch -avv 

# Switch to the branch which follow upstream
git checkout branch-name

# pull content from upstream to local branch
git pull upstream master
```
![pull from remote1](https://github.com/dontcry2013/express-crawler/blob/master/public/img/day9%20pull%20from%20remote.PNG?raw=true)

```
# Synchronize two local branches, master and dontcry
git checkout master
git merge dontcry
git log
```
![pull from remote2](https://github.com/dontcry2013/express-crawler/blob/master/public/img/day9%20pull%20from%20remote2.PNG?raw=true)


## Pull request with specific commits
### 1. For collaborators
```
# Push file into cache
git add . 

# add commit
git commit -m 'commit by yourself' 
```
![pull request1](https://github.com/dontcry2013/express-crawler/blob/master/public/img/day10%20pull%20request.PNG?raw=true)

```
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
![pull request2](https://github.com/dontcry2013/express-crawler/blob/master/public/img/day10%20pull%20request2.PNG?raw=true)


### 2. For forkers -- Git cherry-pick

We cannot perform actions on GitHub UI to select commit. We can use the cherry-pick operation when we want to select a specific commit. It takes a single commit for a branch and introduces it as a new commit to your current branch. This allows us to implement commit specific commits.

The following operations are performed under local branches such as master/dev

![1](https://github.com/dontcry2013/express-crawler/blob/master/public/img/1.png?raw=true)


``` 
# Check the workspace status by doing this after making changes to the file
git status 
```
![2](https://github.com/dontcry2013/express-crawler/blob/master/public/img/2.png?raw=true)


```
# Add&commit, adding a brief description of the changes
git commit –am ’description of the modified’ 
```
![3](https://github.com/dontcry2013/express-crawler/blob/master/public/img/3.png?raw=true)


```
# Look at the version history of the current branch, determine the commit record you want to commit, and copy its version ID
git log 
```
![4](https://github.com/dontcry2013/express-crawler/blob/master/public/img/4.png?raw=true)


```
# Check the workspace status again to make sure all changes have been committed
git status 
```
![5](https://github.com/dontcry2013/express-crawler/blob/master/public/img/5.png?raw=true)


```
# Create a new branch and go to that branch and its remote is the remote you want to commit to (check existing remote with git remote -- v)
git checkout -b newbranch dontcry/master 
```
![6](https://github.com/dontcry2013/express-crawler/blob/master/public/img/6.png?raw=true)


```
# (At this point, due to the different contents on the two branches, the merge is required. Git status can be used to view the files that need to be merged.)
git cherry-pick version ID 
```
![7](https://github.com/dontcry2013/express-crawler/blob/master/public/img/7.png?raw=true)


```
# Submit to the repository with a brief description of the changes
git add .
git commit -m 'add data into database' 
```
![8](https://github.com/dontcry2013/express-crawler/blob/master/public/img/8.png?raw=true)


```
# Push to the remote
git push -u origin upstream 
```
![9](https://github.com/dontcry2013/express-crawler/blob/master/public/img/9.png?raw=true)


The browser opens GitHub and a prompt appears
![10](https://github.com/dontcry2013/express-crawler/blob/master/public/img/10.png?raw=true)


Click Compare & pull request. At this point, we notice that only one commit exists, and then click Create pull request to complete the commit
![11](https://github.com/dontcry2013/express-crawler/blob/master/public/img/11.png?raw=true)


## Git remote
```
# Check remote pool
git remote -v 
```
![git remote](https://github.com/dontcry2013/express-crawler/blob/master/public/img/git-remote.png?raw=true)


## npm
```
# Check the version of the npm
npm -v 

# Install packages
npm install 

# Install eslint globally to check code format
npm install eslint -g

# Install jest globally for tests
npm install jest -g

# Check global version
npm list -g --depth=0

# Check jest version
jest -v
```
![global npm install](https://github.com/dontcry2013/express-crawler/blob/master/public/img/day12%20install%20jest%20and%20eslint%20globally.PNG?raw=true)

```
# Test a file
jest file-name
example: jest selector.test.js
```
![test](https://github.com/dontcry2013/express-crawler/blob/master/public/img/day12%20test%20selector.PNG?raw=true)

```
# Check code format and run test. "go": "npm run lint && npm run test". 
npm run go 
```

## Others
```
# Debug file
node file-name

# Edit file
vim file-name 
```
