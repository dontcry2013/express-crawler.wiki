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
We cannot perform actions on GitHub UI to select commit.We can use the cherry-pick operation when we want to select a specific commit. It takes a single commit for a branch and introduces it as a new commit to your current branch. This allows us to implement commit specific commits.
``` 
huino
njnoibd
```