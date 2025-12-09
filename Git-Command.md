# Log
Log
```bash
git log
```
Graphical log
```bash
git adog
```

# Branch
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

# Merge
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

# Rebase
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

# Cherry Pick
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

# Helper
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