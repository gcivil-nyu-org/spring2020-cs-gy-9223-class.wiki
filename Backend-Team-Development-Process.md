# Github Bootstrap
## How to maintain team branch
The workflow is: backend/develop -> backend-team -> master

Since backend-team is branch protected, syncing it with Master will have to be done via pull request. To speed up this process when backend-team is behind Master, create a branch off Master call sync-backend. Once this is done, a PR from sync-backend can be created into backend-team. DO NOT include your own code in these sync branches, ONLY include updates from master. This ensures that the entire team knows that these PRs are safe, and thus can be immediately approved and merged into backend-team by the first teammate that notices it. (Thanks for Alex's doc)

The develop and master branch must **only be edited through pull request** instead of the git push command

## How to make a pull request
1. Make a new private develop branch: 
   ```
	git checkout -b “backend/feature/feature_discription”
   ```

   This will make your branch name straightforward. 
   
   And then update your branch with backend/develop before coding
   ```
        git pull origin backend/develop
   ```

2. After completing some work, check the following things before you make a new commit:
+ Run scripts/check.sh to check the python code style and run test files
+ Run the code locally and test features
+ Remove unused/comment code, e.g. unused import

3. Make a new commit. 
   ```
	/***Add all changed files into new commit***/
	git add . 

	/***You can choose to create a new commit***/
	git commit -m "commit message"

	/***There are just few changes need to be committed***/
	/***You can choose to use --amend***/
	git commit --amend
   ```
   This will help everyone to check where the bug was created and the details of your work.

4. After committing our code locally, we should merge dev branch into local branch first
   ```
    /***Pull the latest status of origin repo***/
    git pull

    /***Merge the latest team dev branch***/
    git pull origin backend/develop

    /***After dealing with the conflits ***/
    git merge --continue
   ```

5. Push the branch to the remote repo
   ```
	git push origin <your branch name>
   ```

6. Open the github website, and create a new pull request, which merges into backend/develop from backend/feature/feature_discription. Remember to choose a milestone, reviewers and assignees. 

    A reviewer is responsible for code review in order to find any mistakes in the code. 

    An assignee will decide to submit the merge request. (Reviewers and assignees can be the same people). 

    Add related issues if there are.

## Checklist for following a Pull Request

- Assign reviewers if there are none yet.
- The reviewer should say if he will do it and when, ping again if no answer
- If you read the commit and have any opinion about all or part of it,
  say it ASAP. Checklist for reviewing:
  + code style and basic logic
  + is the comment useful
  + are new changes necessary
  + is it documented or has the documentation been updated
- Check if updates meet all reviewers recommendations, and that
  nothing non-reviewed has been introduced.
- Check if the history of the pull request is clean and rebased onto backend/develop. Clean histories are linear and each commit must have a good log message. No merges should be found in such a branch.
- Verify that automatic checks done by CI are successful
- If all checks pass
  + Merge now (Create a merge commit).
  + Otherwise, identify what is missing and ping either a reviewer or
    the author.

## Checklist for reviewing a PR

### What to do?
1. Perform the following checks (Bureaucratic and Contents)
2. Comment the contents of the files
3. Write a review about it, asking for changes and add tickboxes to the original post
4. (Optional) Contribute by suggesting changes or even PR/commits.
5. If you need help, tag a friend or ask a review from them.

### Bureaucratic checks
- Is the PR rebased or at least mergable with master? If not, ask the author of the PR to do it.
- Is the history tidy? (no merge, only meaningful commits) If not, ask the author to tidy up.
- ChangeLog and doc are present and complete? If not, ask for it.
- Check that there is a milestone.

### Contents checks
- Are the ChangeLog and doc understandable by whomever it concerns?
- Are the naming convention consistent, between themselves and with the library?
- Are the modifications located in the right part of the section/file/package/library?
- Are the results general/specific enough? Are they not superseeded by material from the library?
- (If applicable.) Play with the contents in a local workdir, find limits and corner cases.


## How to manage commits
### Reset current HEAD to the specified state
1. Use git log --oneline to view the log history, for example:
   ```
   c5d4e00 (HEAD -> backend-team, origin/backend-team) Merge pull request #57 from gcivil-nyu-org/backend/master
   74fb9cd (origin/backend/master, origin/backend/develop) Merge pull request #54 from gcivil-nyu-org/backend/develop
   52a4600 Merge branch 'master' into backend/master
   6e6b461 Merge pull request #52 from gcivil-nyu-org/backend/feature/code-formatting
   ```
   Pay attention to the code at the beginning of each line. We use this code to represent this commit. 

2. Scenario A: We find that some changes in the first commit lead to some errors and we want to investigate the code before these changes:
   ```
	git reset 74fb9cd
   ```
   After investigation, we need to shift back to the first commit and fix the errors
   ```
	git reset c5d4e00
   ```

3. Scenario B: The latest commit leads to horrible errors and it's quite difficult to fix it. We want to shift to the second commit and remove the first commit.
   ```
	git reset --hard 74fb9cd
   ```
   The difference between reset hard or not:

   If we use the '--hard', all commits after the target commit will be removed. You can use git log command to check the difference. While we may reset hard by mistake, then we can use git reflog to find the commit code we need.

### Apply the changes introduced by some existing commits
1. We want to merge several commits from other branches into ours. First, we use git log to find the target commit codes.
   ```
       git checkout other_branch
       git log --oneline
       23d9422 [Description]:other_branch commit 3
       2555c6e [Description]:other_branch commit 2
       b82ba0f [Description]:other_branch commit 1
   ```
2. We shift back to our branch and merge commits into it.
   ```
       git checkout targe_branch
       git cherry-pick 23d9422
   ```

## Tips
1. Sometimes we haven't finished our work yet, but we need to checkout to another branch. And we also don't want to git add changed files. In this case, we can use git stash command to buffer the current work.
   ```
	/***Push the changes****/
	git stash 

	/***Pop the changes*****/
	git stash pop
   ```


