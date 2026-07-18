# Overview
The 6220_2026 software uses GitHub and WPILib Visual Studio Code (VSCode) for the git workflow.  Before proceeding, you should have set up a GitHub account and installed WPILib VSCode on your computer.  In WPI VSCode, you should have cloned the git repo: https://github.com/Team-6220/6220_2026.git.

The 6220_2026 workflow uses 3 types of branches: "**main**", "**dev**", and **Issue specific branches**.  All code changes are tracked by using the GitHub "Issues".  Descriptions of the different branches, use of Issues, and development process are presented below.

# Branch Descriptions

## "main" branch
The "**main**" branch is meant to contain competition ready software.  The code should be cleaned up, free of any test code, commented properly, and follow the Google Java coding style.  The "**main**" branch is updated by **system testing** the "**dev**" branch on the competition robot, then merging it to "**main**" if all tests pass.  

## "dev" branch
The "**dev**" branch is meant to contain working, **unit tested** code.  The code should be cleaned up, free of any test code, commented properly, and follow the Google Java coding style.  The "**dev**" branch is updated by **unit testing** an **Issue specific branch**, then merging it to "**dev**" if all tests pass.

**Note**: DO NOT put "placeholder files" inside dev -- just let the subteam leads make them inside the branch to avoid merge conflict down the road (they usually will not use your placeholder files anyways)

## Issue specific branches
**Issue specific branches** are used to develop and test code changes.  These branches are also called "feature branches".  Each Issue should have its own corresponding branch.  During development, there are no restrictions on the type or quality of code that can be checked into these branches.  However, in order to merge the changes into the "**dev**" branch, the code must be cleaned up and unit tested.


***

# Code Change Workflow
All code changes are initiated by creating an Issue.  The issue is used to create "**Issue-specific-branches**", where code changes can be developed and tested.  The code changes are then propagated to the "**dev**" and "**main**" branches.  An overview of the process is shown below.

![RoboticsGitFlow_v3_1](https://github.com/user-attachments/assets/f995168b-7b6a-4c63-93d6-77d37377a8e4)


***

# Updating the "dev" Branch
The 6220 software uses the following procedure for checking changes into the "**dev**" branch:

### 1. In GitHub, create an Issue describing what you're working on.
   * In a web browser, go to the GitHub site: https://github.com/Team-6220/6220_2026
   * Go to the [Issues](https://github.com/Team-6220/6220_2026/issues) tab and click on [`New issue`].
   * Fill out title and description.  May include links, pictures, background information, conversations, thoughts, etc.
### 2. Create an "Issue-specific-branch" ([example video link](https://youtube.com/shorts/FJet4ySW_Ek?si=CZyV-cxZNE7YHOsq)).
   * In GitHub, open your Issue and click on the "**create a branch**" link on right hand panel.
   * Click on [`Create branch`] button.
   * Note: Pull requests from this branch will automatically be linked to this Issue.
### 3. In VSCode, clone the git repo and check out your "**Issue-specific-branch**".
   * In VSCode, go to the TERMINAL window (bottom right) and do the following:
```
     git fetch origin
     git checkout <Issue-specific-branch>
``` 
### 4. Do work on your "**Issue-specific-branch**" until you're ready to commit your changes.
   * In VSCode, modify the source code and **TEST** your changes. 
### 5. Stage and commit your changes.  Make sure to only stage changes related to your Issue.
   * In VSCode, go to the TERMINAL window (bottom right) and do the following:
```
     git add <filenames>
     git commit -m "your commit message"
``` 
- **NOTE**: If you want to stage all the changed files, then just do `git add .`. If you want to select lines on which to commit and which not to commit, use the GUI or search up how to do git staging interactively.
- **NOTE**: You should have good commit messages. For how to write good commit messages, look [here](https://github.com/Team-6220/6220_2025/wiki/Reference-%E2%80%90%E2%80%90-Git-commit-standards)

### 6. Update your "**Issue-specific-branch**" (if necessary).
   * If the "**dev**" branch have _any_ changes (updates, etc.) while you were working, then you should [update your "**issue specific branch**"](https://github.com/Team-6220/6220_2026/wiki/6220_2026-Git-Workflow/_edit#updating-your-issue-specific-branch) before you keep working.

### 7. Re-test your code (if necessary)
   * **IMPORTANT**: If you had to resolve merge conflicts in Step 6, **REBUILD** and **RE-TEST** your code!
### 8. Push your changes.
```
     git push
```
### 9. Do a pull request to merge your changes into the "**dev**" branch.
   * In GitHub, go to the [Pull Requests](https://github.com/Team-6220/6220_2026/pulls) tab and click on [`New pull request`].
   * Click on [`compare: dev`] and select your "**Issue-specific-branch**" (eg. #80 New wrist encoder offset).
   * Click on [`Create pull request`].
   * Modify title (commit message) if desired
   * In the description, write `Fixes #<IssueNum>` to link the pull request to the Issue and automatically close the Issue after the merge. Optionally, write `See #<IssueNum>` instead to link to the Issue but not close it. Example:
```
     Fixes #123
```
   * Click on [`Create pull request`].
   * **IMPORTATANT**: If you want to cancel your pull request, you **MUST** do so **BEFORE** an approver does the merge to "**dev**".  Once the merge to "**dev**" is complete, you must create a new Issue to fix any remaining problems.  Click on [`Close pull request`] to cancel.
   * **Note**: If you created the branch from an issue, the issue will be automatically linked. If no issue is linked, you can always go to the right and link with the issue under "Development" section.
### 10. The **2025-reviewers** team is automatically assigned to review your pull request.
   * One of the **2025-reviewers** team will need to approve the pull request before it can be merged to "**dev**".
   * Optional: You can add additional reviewers if you want specific people to review it as well.
### 11. The approver will click on [`Squash and merge`] to merge your changes to "**dev**".
   * All your changes will be squashed into a single commit.
   * **Note**: Avoid making multiple pull requests from a single "**Issue-specific-branch**". If you try to rebase after you've already merged a commit to the "**dev**" branch, it will mess up the history of the "**dev**" branch.


***


# Working on Your **Issue-specific-branch**

## Updating your **issue-specific-branch**
You should update your **Issue-specific-branch** if they have been out for a long time (1+ week), or if dev has new commits/changes.

You can update it in two ways:
1. Rebase, click [here](https://www.youtube.com/watch?v=DkWDHzmMvyg&t=131s) for a tutorial on rebasing.
```
     git fetch origin
     git rebase origin/dev
```

> ### If the rebase succeeds, keep working.  If the rebase fails and you're unsure how to do it, you can abort the rebase and create a new branch instead.
>    * In VSCode, go to the TERMINAL window (bottom right) and do the following to abort the rebase:
> ```
>      git rebase --abort
> ```
>    * In GitHub, open your Issue.
>    * Click on the gear symbol next to "Development" and then click on "**create a branch**".
>    * Add a version number to the suggested branch name (e.g. "**Issue-specific-branch-v2**").
>    * Click on [`Create branch`] button.
>    * Redo steps 3 through 6 using "**Issue-specific-branch-v2**".
2. Merge
You can merge by running the following lines of code, assuming you're on your feature branch
```
git fetch origin
git merge origin/dev
```
For more detail in merging, checkout [this](https://www.youtube.com/watch?v=XX-Kct0PfFc) tutorial.

### When to merge and when to rebase?
   * If both touched the same file(s), then merge
   * Otherwise, rebase is fine


**Note:** If you rebase you're essentially OVERWRITING history (vs. merge you're COMBINING HISTORIES). Either case if you mess up the end result will be lost progress. However, when dealing with both touching the same file(s), merge will show merge conflict vs. rebase sometimes will sliently overwrite. Even if you merge MAKE SURE YOU CHECK EVERYTHING (under the source control, or access it by pressing ctrl + shift + g, then g)
<img width="1920" height="720" alt="Where to look for merges" src="https://github.com/user-attachments/assets/222cbc2d-9f8b-407d-a7c7-78e08f21c6a4" />
^ Where the list of merged/rebased stuff is

## Things to keep in mind when working on your **issue specific branch**
1. Only change things that's related to your issue, if you see something's wrong (even if it's very tiny), make an issue
> Reason: if you change things that doesn't need to be changed, e.g. naming in RobotContainer, rebasing/merging will be disastrous
2. (Especially after you merge/rebase) Don't touch other people's code, if you have any confusion, reach out to the person who changed them and make a new issue!
You will see code that's new, don't change them.
> Reason: You have work that dev doesn't have, and if you changed stuff that's not yours, it will make combining everything down the line a lot more complicated.

## Best Practices for Preparing a Commit for a Pull Request
1. **Make small, focused commits** – Try to make each commit a single logical change (e.g., "Tune Elevator PID filter", not "Get robot working").
2. **Stage intentionally** – Selectively stage files to control what’s included.
3. **Test before committing** – Ensure your changes work and don’t break existing code.
4. **Keep history clean** - Avoid committing debug/temporary code.  Consider squashing commits before merging.
5. **Write clear, concise commit messages** – Use imperative mood (e.g., "Add PID filter to Elevator motor control", "Clean up comments in Constants.java").


***


# Collaborating on an "Issue-specific-branch"
Sometimes, you may want to collaborate with other programmers on an "**Issue-specific-branch**". You can do this by pushing your changes, but not doing a pull request. Use the following procedure:

### 1. Commit your changes.
   * In VSCode, go to the TERMINAL window (bottom right) and do the following:
```
     git add <filenames>
     git commit -m "your commit message"
```
### 2. Push your changes.
```
     git push
```
### 3. Notify the other programmer(s) that the **"Issue-specific-branch"** has been updated in GitHub.
   * In Discord, use the **progress-updates** channel to report your work for the day.  Include:
      * Where you pushed your changes
      * Description of any git merging or rebasing activity
      * What the status of the code is (what's working and not working)
      * What work needs to be done
### 4. Other programmers should do the following to get the latest updates from GitHub:
   * In VSCode, click the branch icon (in the lower left corner) and select the **"Issue-specific-branch"** in the drop down menu.
   * If the **"Issue-specific-branch"** isn't there, select the **dev** branch, then click on the "Refresh" icon (top left of window).  Then try to select the **"Issue-specific-branch"** again.


***


# Updating the "main" Branch
The 6220 software uses the following procedure for checking changes into the "**main**" branch:
1. Perform **system test** with "**dev**" branch on the competition robot.
2. If all tests pass, do a pull request to merge the "**dev**" branch into the "**main**" branch.
3. Click on [`Merge commits`] to do the merge.


***

# IMPORTANT Notes (Please read!!)

**Important:** You _never_ want to rebase dev on to a feature branch if that branch had already been merged/squash and merged on to dev. That will cause you to have duplicated changes (see below for a quick demo). Make a new issue then make a new branch instead (it's a lot of work if you only missed 1 line but it prevents duplicated history)
```
before merge:
dev:     A---B
feature:      \---C---D---E
after squash and merge (squash and merge is S):
dev:     A---B---S
feature:      \---C---D---E

If you rebase dev onto feature again, you're reapplying the things that's already in dev
```

**Important:** If someone else want to keep working on the branch after you rebase OR **before you start a pull request if you're done**, you need to do a few things.
> 1. When you're pushing, do ```git push --force-with-lease```(git might give you a warning if someone else pushed stuff to the branch and you don't have it on your local repo, if that's the case you should consult ChatGPT to figure  things out, most likely you'll have to rebase local to remote after you pulled remote)
Stop here if you want to make a pull request. Proceed if someone else is working on it.
> 2. Tell the other people who are working on that branch to stash everything they want to keep. `git stash` (Note: if you have untracked files, aka new files that you created and you want to stash it with them, use `git stash -u`)
For more information you can watch [this video](https://youtu.be/lH3ZkwbVp5E?t=65)
> Then run
> ```
> git fetch origin
> git checkout <branch>
> git reset --hard origin/<branch>
> ```
> Git reset --hard means to throw away _all _the staged local changes and make your local branch exactly match the remote branch.
> Then they can run `git stash pop` to re-apply those changes and commit them if they want or keep working on it. They should be able to run `git push` without the `--force-with-lease" tag and resume their normal workflow.

**To sum it up**: When you want to work on an issue, open it first, then create a branch. Before you want to start a pull request, _rebase_ dev branch on your local repo while on your feature branch (if dev is ahead), test it and make sure everything work, then start a pull request on github and _squash and merge_ your commits on to dev. This should prevent you from have to solve merge requests when you open a pull request.

```
git checkout your-feature-branch
git fetch origin
#Rebase your feature branch onto the latest dev before open a PR
git rebase origin/dev
git push --force-with-lease
#Then you open a pull request and squash and merge on github
```

**Important:** _Never_ merge the same branch into both `dev` and a feature branch! For shared updates (like WPILib version bumps), create the update branch from `dev`, make your changes, and merge it back into `dev`. Then, rebase your feature branches onto `dev` to pick up the update. Merging the same update branch into both `dev` and a feature branch will create duplicate history when you later rebase `dev` onto `feature-branch`.
