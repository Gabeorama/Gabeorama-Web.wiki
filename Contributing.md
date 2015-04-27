# Contributing #
Here are a few things to keep in mind while commiting. 
## TL;DR ##
* [Branching model](http://nvie.com/posts/a-successful-git-branching-model/)
* Tabs = 4 spaces
* Line ending LF (\n)

### Branching ###

You'll probably want to read this <http://nvie.com/posts/a-successful-git-branching-model/>. Here are the main points summarized.
* Hotfixes -> new hotfix branch -> Merge to master and develop
* Bugfixes -> develop/release/both
* New project/feature -> new branch
* Project/feature completed and relatively stable -> merge to develop
* Target reached for develop -> new release branch
* Release branch ready for release -> merge to master and back up to develop

### How to ###
It might be better to just ask someone if you really need to look here, but here we go:

**New Branch**

This is needed when you are about to start working on a new project or feature. It is important that feature branches branch of the development branch, while hotfixes branch of the master branch. We use separate branches to make sure we don't mess up each others code (which is bad).

The basic syntax is `git checkout -b <feature name> <branch to branch of>`. This means that to create a new feature called "pacman", you would execute `git checkout -b pacman develop`.

**Merging back up**

When said feature is done, and relatively stable, you can think about merging it back to the development branch. This signalizes that the code is ready for rolling out with the next release.

1. Switch to the branch you are merging *to*: `git checkout develop`.
2. Merge the branch, and keep the commits on it's own branch: `git merge --no-ff featurebranch`.
3. Delete the now-useless branch: `git branch -d featurebranch`.
4. Push changes: `git push origin develop`.