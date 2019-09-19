1. Fork your own repository from the main one by using the "Fork" button in the upper right corner on the main Github web page for Zonemaster.

2. Clone the new, forked repository to your own machine.

3. Add a remote for the main repository (from now on called "upstream") like this:
    
    `git remote add upstream git@github.com:zonemaster/zonemaster.git`

4. From now on, you can fetch new changes from the upstream repository like this:
    
    1. `git checkout master`
    1. `git fetch upstream`
    1. `git merge --ff upstream/master`

5. While on you master branch, create a new branch to work on. Make sure to give it a descriptive name.
    
    `git checkout -b fix-issue-666`

6. Do all the work. All the commits you make on this branch will be included in the pull request later.

7. Once everything is done and `make test` passes as it should, push the work branch to your own github repository.
    
    `git push origin fix-issue-666`

8. When you go to the main page for _your_ Github repository now, you should see a yellow field in the middle which says that you just pushed a branch, and with a button that offers to create a pull request for that branch. Click that button. You will then be taken to the page for creating (and editing) pull requests. Make sure the request contains all the commits you intended it to, and only those requests, maybe write a comment on the pull request as a whole and finally click the create button.

9. Wait for the pull request to be merged. If the reviewers request changes, do those changes on the same branch where you did the work and just push it again.