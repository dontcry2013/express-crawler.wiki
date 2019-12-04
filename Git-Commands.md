# Git Instructions

***

## Menu
* [Git commands](#Git-Commands)
  * Git branch
  * Git remote
  * Git pull
  * [Git cherry-pick](#git-cherry-pick)
  * Pull Request
* Daily Routine
* Wiki MarkDown manufacture

![git branch](https://raw.githubusercontent.com/dontcry2013/express-crawler/master/public/img/git-branch.png)

## Git commands

``` shell
 # Check branch
 git branch -avv
 git branch new-branch-name
```

## Git branch
``` shell
# add remote pool
git remote add donctry(remote pool name) https://github.com/dontcry2013/express-crawler.git (remote pool url) 
# Pull remote package and merge
git pull dontcry master 
# download from remote pool
git fetch dontcry 
# merge remote and local
git merge 
git pull origin master # Pull files from your own pool
git log # Check log information
git status #  Check status
git branch -avv # Check branch
vim index.js(file name) # Edit file 
git add . # Push file into cache
git commit -m 'commit by yourself' #  add commit
git checkout 'branch name' #  Switch to another branch
git merge dev # merge
git push origin master # push to own remote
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

``` 

git status 
# Check the workspace status by doing this after making changes to the file
```

```
git commit –am ’description of the modified’ 
# Add&commit, adding a brief description of the changes
```

```
git log 
# Look at the version history of the current branch, determine the commit record you want to commit, and copy its version ID
```

```
git status 
# Check the workspace status again to make sure all changes have been committed
```

```
git checkout -b newbranch dontcry/master 
# Create a new branch and go to that branch and its remote is the remote you want to commit to (check existing remote with git remote -- v)
```

```
git cherry-pick version ID 
# (At this point, due to the different contents on the two branches, the merge is required. Git status can be used to view the files that need to be merged.)
```

```
git add .
git commit -m 'add data into database' 
# Submit to the repository with a brief description of the changes
```

```
git push -u origin upstream 
# Push to the remote
```

```
The browser opens github and a prompt appears
```

```
Click Compare & pull request. At this point, we notice that only one commit exists, and then click Create pull request to complete the commit
```

