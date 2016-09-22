## Get ready

* Use your github account to sign up into gerrithub

* Send me your gerrithub username

 You will be added to **Fillwave_developers** group.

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