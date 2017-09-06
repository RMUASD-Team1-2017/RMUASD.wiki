This guide is made to help users commit their work to the git repository.
We are following a structure similar to the one found here: http://nvie.com/posts/a-successful-git-branching-model/

# Important notice
Never push to the remote with -f or --force unless you absolutely know what you are doing! If you are reading this guide, it probably means that you should not even consider doing this. If you do this, you potentially delete other peoples work with no possibility for recovery.

# Setup
Be sure you have followed the guide in "Setup", and have the repositories up and running.

# General Flow
Say you want to do some work on the project, then you simply have to follow these steps...

## Add Issue
1. Go to the repository at Github.com: https://github.com/RMUASD-Team1-2017/RMUASD
2. Click on the Issue tab in the top. 
3. If the issue is already open and it is software based, continue to "Make Branch".
4. To create a new issue, click on the "New Issue" button to the right.
5. Write a title that briefly explains the issue, and follow it up with a more detailed description.
6. Remember to assign it if possible, and add appropriate labels. See Issue #10 for example.
7. If the issue is software based, make a branch.

## Make Branch
Open a terminal and cd into the repository.
Create a new branch by using the git command line tool, and give it the name iss<issue number>/simple_name.
Remember to branch out from develop.

```bash
git checkout -b iss10/test_issue develop
```

Do some work on your branch, adding and editing files.
To commit and push your changes do the following.

Add files/changes. (Please avoid using *)
```bash
git add files_or_folders
```
If you want to remove files, remember to do it using Git
```bash
git rm somefile
```

You can see which files have been changed, and if they are staged for commit using status
```bash
git status
```
If you want to see which edits was made since last commit simply do
```bash
git diff
```

Commit with an appropriate message.
```bash
git commit -m "Changed this and that"
```

The first time you push to the remote you need to do the following.
Otherwise you can just do a regular 'git push'.
```bash
git push --set-upstream origin iss10/test_issue
```

## Merge feature back to develop
When you are done with your work and the feature is now working (issue solved), you can merge the changes back to develop.

Go to the repository on github.com: https://github.com/RMUASD-Team1-2017/RMUASD
Click on the button "New pull request" which is located to the right of the branch dropdown menu.

Now choose develop as base and compare it with your own branch. (base: develop ... compare: iss10/test_issue)
Write a title for the merge, and write a comment if necessary.
Complete by clicking the button "Create pull request".

On the following site, wait for the checks to pass (thanks Stefan).
When everything is green, the request is ready to merge. If you are sure there is no problem, go ahead and merge the pull request. Otherwise you can ask someone else to review the request before merging.

After the merge is done, remember to delete the branch both locally and remotely.
To delete the branch you can either use the button that comes up at the webpage when you complete the merge, or do the following through a terminal and git commands.

Delete branch remotely.
```bash
git push -d origin iss10/test_issue
```

Delete branch remotely.
```bash
git branch -d iss10/test_issue
```

## Stashing changes
If you have made some changes, but wants to discard them and return to the last commit, simply stash the changes
```bash
git stash
```

If you regret later you can return to the state of your stash
List stashes with
```bash
git stash list
```
And return to the stash
```bash
git stash apply <stashname>
```