---
title: Adding a Git Baselibs Component
last_updated: 2018-01-24T17:15:32+00:00
---
## Adding a Git Baselibs Component Steps

This will use gFTL as an example.

### Create a new repository

On the developer Github, create a new repository named `ESMA-Baselibs-gFTL`.

### Make directory and initialize

On your desktop, make the directory:

`$ mkdir ESMA-Baselibs-gFTL`  
`$ cd ESMA-Baselibs-gFTL`  
`$ git init`

### Copy over source code and commit

`$ rsync -avi --delete --exclude '.gitignore' --exclude '.git' /ford1/share/gmao_SIteam/Baselibs/Submodules/gFTL-1.0.1/ /ford1/share/gmao_SIteam/Baselibs/Submodules/ESMA-Baselibs-gFTL/`  
`$ git add .`  
`$ git commit -m "Add source for gFTL 1.0.1"`  
`$ git remote add origin git@developer.nasa.gov:mathomp4/ESMA-Baselibs-gFTL.git`  
`$ git push -u origin master`

### Create vendor branch

For future use, create the vendor branch now:

`$ git checkout -b vendor`  
`$ git tag -a vendor/1.0.1 -m "Tag vendor/1.0.1"`

If you need to check things out, run `tig` to verify:

`$ tig --all`

### Push our changes

`$ git checkout master`  
`$ git push --all`  
`$ git push --tags`

The all push moves both branches over, and the tags for the vendor tag.

### Create our version tags

Because the .gitmodules file that submodules works with only accepts branches, we create a "fake" version branch, push it, and do a normal tag:

`$ git branch version/1.0.1`  
`$ git push origin version/1.0.1`  
`$ git tag -a 1.0.1 -m "Tag version 1.0.1"`  
`$ git push --tags`

## Main Repo

We need to add/update the `.gitmodules` in the main ESMA-Baselibs repo to refer to the new version/<num> branch. To do this, first do a nice clean checkout of the repo for safety:

`$ git clone --recursive -j 4 git@developer.nasa.gov:mathomp4/ESMA-Baselibs.git`

Then, you can go into it and edit `.gitmodules`. Once you've changed the branch to use then issue:

`$ git submodule add -b version/1.0.1 git@developer.nasa.gov:mathomp4/ESMA-Baselibs-gFTL.git gFTL`

This should add something to the `.gitmodules`
