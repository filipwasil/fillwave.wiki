= Starting with development with gerrit =

1.1) Use your github account to sign into gerrithub and open the project page:

1.2) Send me your gerrithub username ([f[i[l[l[w[a[v[e[@[g[m[a[i[l[.[c[o[m) and your ssh public key

You will be added to **Fillwave_developers** group.

1.3) Clone the repo:

After you are logged to gerrithub you should enter this page:

https://review.gerrithub.io/#/admin/projects/filipwasil/fillwave

and clone the repo (press the "ssh" tab to generate the link)

2) Workflow

2.1) Write some great code

2.2) Pushing to dev_master branch:

git push  ssh://<USER>@review.gerrithub.io:29418/filipwasil/fillwave <CHANGES>:refs/for/dev_master

<USER> -> gerrithub user (ex: filipwasil)
<CHANGES> -> your changes (HEAD~100, HEAD^^^^, HEAD, branch name or whatever)
<REMOTE_BRANCH> -> branch you want to add the changes to. We always use **dev_master** here

2.3) To update a patchset do

