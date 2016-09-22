## Get ready

* Use your github account to sign up into gerrithub
* Upload to gerrithub your public ssh key
* Send me your gerrithub username, so i can add you to **Fillwave_developers** group.

## Clone the repo from gerrithub remote

* After you are logged to gerrithub you should enter this page:

https://review.gerrithub.io/#/admin/projects/filipwasil/fillwave

and clone the repo (press the "ssh" tab to generate the link)

Not that you should have the remote from gerrithub (Not from github)

## Workflow

* Write some great code

* Push to dev_master branch on gerrit remote :

    git push  ssh://YOUR_USER@review.gerrithub.io:29418/filipwasil/fillwave YOUR_CHANGES:refs/for/dev_master

* Update a patchset if you need by amending the local commit:

    git commit --amend

    git push ssh://YOUR_USER@review.gerrithub.io:29418/filipwasil/fillwave YOUR_CHANGES:/for/changes/CHANGE_CODE

* After successfull review your commit will be merged to dev_master and CI builds will be trigerred
* After successfull builds your change is going to be pushed to master


In case of any problems let me know.

[f[i[l[l[w[a[v[e[@[g[m[a[i[l[.[c[o[m

## Project management

https://zube.io/boards/43120442

## Quick links:

### Gerrit clone repo 
git clone ssh://YOUR_USER@review.gerrithub.io:29418/filipwasil/fillwave
### Gerrit all commits
https://review.gerrithub.io/#/q/project:filipwasil/fillwave
### Gerrit all opened reviews
https://review.gerrithub.io/#/q/project:filipwasil/fillwave
### Zube sprint board
https://zube.io/projects/2082/sprintboard
### Gitter team chat
[![Join the chat at https://gitter.im/filipwasil/fillwave](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/filipwasil/fillwave?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)