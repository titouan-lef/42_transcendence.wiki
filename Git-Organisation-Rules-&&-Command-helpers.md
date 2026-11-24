## Git Rules
### Start contributing
- Define the rule of branch conflicts :
```bash
git config pull.rebase true
```

- Initialize graphical log :
```bash
git config --global alias.adog "log --all --decorate --oneline --graph"
```

### Commit Rules
- Merge/rebase on the `main` branch as soon as a feature is done.
- Merge/rebase on `main` must be made during certain time slots. Avoid doing so before lunch break or the end of the day and when no one is present. Above all, do not do so on Friday evenings or weekends.
- Always let mates know before merging/rebasing on `main` (to avoid multiple merges/rebases at the same time).
- Follow the commit format :
```bash
git commit -m '<KEY_WORD>(<feature>): <title>' [-m '<description>']
```

- Commit must relate to one thing. If two `KEY_WORD` are possible, maybe you should do two commits.

Type | KEY_WORD | Explain
--- | --- | ---
Base | `ADD`<br>`REMOVE` | Add new feature.<br>Remove useless feature.
Update | `UPDATE`<br>`REFACTO`<br>`PERF`<br> | Update an existing feature.<br>Completely change/reorganize an existing feature or the project architecture.<br>Update an existing feature to increase performance whitout change code logic.
Fix | `FIX`<br>`STYLE` | Fix a mistake.<br>Fix the formatting of the code whitout change code logic (norm).
Other | `WIP`<br>`DOCS`<br>`TEST` | Work In Progress.<br>Add or update documentation, like readme or comments (code is not changed)<br>Code relate to unit test.

- `feature` is the project part (broad or 	precise) relate to the commit (ex: front, back, game) :
  - in lowercase for a feature.
  - with the element's name for specific element like class or file.
  - `*` to refer to the entire project.
- `title` must be one short sentence (less than one line and ideally a half lines).
- `description` is optional, but it is recommended to detail the title.

### Branch Rules
- A branch must be created for each feature.
- branch is always in lowercase.
- Assign a pull request for the base branch and create it for the specific branch.

## Command helpers
### Log
Log
```bash
git log
```
Graphical log
```bash
git adog
```

### Branch
See all branches in local (and what is the current branch)
```bash 
git branch
```
See all branches (and what is the current branch)
```bash 
git branch -a
```
Create a new branch `branch_name`
```bash
git branch <branch_name>
```
Remove a branch `branch_name` (before remove the local branch)
```bash
git push <remote> -d <branch_name>
```
Remove a local branch `branch_name` (think to switch on an other branch before)
```bash
git branch -d <branch_name>
```
Switch to a branch `branch_name`
```bash
git switch <branch_name>
```
Update a local branch
```bash
git switch <branch>
git pull
```
Update your branch with current `main`
```bash
git switch <branch_name>
git status
git push
git pull <remote> main
```
Remove local branch removed on github
```bash
git fetch --prune
```

### Merge
1. Switch to `main`
```bash
git switch main
```
2. Update the local `main`
```bash
git pull
```
3. Merge your work in `main`
```bash
git merge <branch_name>
```
4. Fix conflicts and check that everything is working properly

5. Add modifications
 ```bash
git status
git add <files>
``` 
6. Commit the modifications
```bash
git merge --continue
```
7. Push modification
```bash
git push
```

To cancel a merge (cancel at the last `--continue`)
```bash
git merge --abort
```

### Rebase
1. Switch to `main`
```bash
git switch main
```
2. Update the local `main`
```bash
git pull
```
3. Rebase your work in `main`
```bash
git rebase <branch_name>
```
> [!WARNING]
> if `main` contains a merge commit that's not present on your current branch, use `git rebase <branch_name> --rebase-merges` to preserve the branch structure during rebase.

4. Fix conflicts

5. Add modifications
 ```bash
git status
git add <files>
``` 
6. Pass to the next commit
```bash
git rebase --continue
```
7. Push modification
```bash
git push
```
8. If push is not working, check if local `main` has its old commit and all rebase commits :
```bash
git adog
```
9. Call a mate to validate.
10. Force the push (dangerous) :
```bash
git push --force-with-lease
```

To cancel a rebase (cancel at the last `--continue`)
```bash
git rebase --abort
```

### Cherry Pick
This is used to apply the changes introduced by some existing commits on another branch.
Handling a cherry pick is a bit similar to a [rebase](#rebase).
1. Switch to `the branch you want to get the commits from`
```bash
git switch <origin_branch>
```
2. Update the local branch
```bash
git pull
```
3. Switch to `the branch you want to apply the commits to`
```bash
git switch <your_branch>
```
4. Select the commits you want to apply
You can rather select manual the row of commits, for example for the 4th to 2nd commit from the top:
```bash
git cherry-pick <origin_branch>~4 <origin_branch>~2
```
Or select the range of commits:
```bash
git cherry-pick <first_commit>..<last_commit>
```
Or select only the last commit:
```bash
git cherry-pick <origin_branch>
```
Or select all the commits of this branch:
```bash
git cherry-pick ..<origin_branch>
```
5. Fix conflicts

6. Add modifications
 ```bash
git status
git add <files>
``` 
7. Pass to the next commit
```bash
git cherry-pick --continue
```
8. Push modification
```bash
git push
```

### Helper
Change the message of the last commit
```bash
git commit --amend
```
Cancel the last commit (go back just before validate the last commit)
```bash
git reset --soft HEAD~1
```
Remove the last commit (remove commit and modifications)
```bash
git reset --hard HEAD~1
```
View logs and hide logs
```bash
git reflog
```
Merge the last `n` commits into a single commit.
1. Define the number of last commits to change
```bash
git rebase -i HEAD~<n>
```
2. Change the `n-1` last commit from `pick` to `squash`
3. Quit Vim (Echap and :x)
4. Give name to the new commit which contains merge commits
5. Push
  - If the commit was not pushed
```bash
git push
```
  - **If the commit was pushed.**, force push to apply modifications
```bash
git push --force-with-lease
```