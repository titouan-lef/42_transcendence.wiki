# Create a pull request

When you create a branch and do the first push, you must `--set-upstream` the branch:

<img width="573" height="144" alt="image" src="https://github.com/user-attachments/assets/68259410-5a99-44e9-8c4f-625a2ec23ce6" />

When a branch is created, you can get the pull request URL:

<img width="623" height="302" alt="image" src="https://github.com/user-attachments/assets/b7e5121d-6968-4eee-89aa-7cdd5ea1d26c" />

# Fill a pull request

When you arrive on the page, you must fill/select :
1. Title
2. Description (list of tasks or only a short description if you use "Milestones" and "Issues")
3. Reviewers (all mates)
4. Assignees (you)
5. Milestone (if you use it)

You can add documents, images or links related to the pull request if you want. You can also add a title, checkboxes (they can be checked after creation), code blocks...

<img width="1282" height="529" alt="image" src="https://github.com/user-attachments/assets/43fe1b2c-270f-4a11-9eeb-ff3518c65a1b" />

When it is done, you can click on "Create pull request".

# See all pull requests

All pull requests can be followed in the menu "Pull requests" of GitHub:

<img width="1602" height="272" alt="image" src="https://github.com/user-attachments/assets/ad1bb043-ca13-45ab-9b02-8ce07b4c64b5" />

# Add a review to approve or request changes

When you see a pull request of another mate, you can add a review to approve his work or request changes.
To push on the main branch, many reviews (one by a different mate) are required.

To add a review, click on the button "Add your review" (the button is hidden if the pull request doesn't need review currently):

<img width="1255" height="504" alt="image" src="https://github.com/user-attachments/assets/dc460549-67c8-47e9-b60d-377c611291ca" />

See the code and check if everything seems correct.

If you need explanations or see errors in the proposed changes, you can add one or more comments by selecting the relevant lines of code:

<img width="887" height="392" alt="image" src="https://github.com/user-attachments/assets/a2774b49-08fb-4dab-84f1-74ca443e01e5" />

The button "Comment" creates only a comment (use it for a proposal, not for a change) and the button "Start a review" allows you to add the comment in your review.
If you have already started a review, you can click "Add review comment".

> [!TIP]
> You can create a comment on your own pull request to ask questions, request help about a problem or suggest an alternative solution, for example.

When you have written all comments, you can click on the button "Submit review":

<img width="1550" height="386" alt="image" src="https://github.com/user-attachments/assets/1d2ac776-b7aa-40ea-944c-171bdcd65835" />

In the new form, write a recap of your review and select the type of review you would like to leave:

<img width="674" height="763" alt="image" src="https://github.com/user-attachments/assets/26349da2-4ed5-4348-8f86-3f32d57a01ef" />

- "Comment" is used to do feedback without approving changes. The developer will not be required to make changes, but another developer will have to do a review to approve changes and allow a rebase on the main branch.
- "Approve" allows you to approve the change, and if the number of approved reviews is reached, the developer will be able to rebase his branch.
- "Request changes" requires the developer to make changes that will need to be validated again once completed.

Click on the button "Submit review" to finish your review.

You can see your review on the pull request:

<img width="943" height="748" alt="image" src="https://github.com/user-attachments/assets/7fa576b2-24cd-40ce-9890-f4937ab614fd" />

# Ask for a new review

To ask for a new review after you have changed your code, you can click on the double circle arrows:

<img width="1359" height="392" alt="image" src="https://github.com/user-attachments/assets/acf0462a-e168-433f-b4f8-ef12a3decf4a" />

# Resolve conflicts

If you have conflicts with the main branch, you will need to fix these before you can rebase your work:

<img width="957" height="562" alt="image" src="https://github.com/user-attachments/assets/9b0b1587-4094-4893-a12e-2ee18d24d4f5" />

1. Start by getting the latest version of the project (without merging changes into your branch)

```bash
git fetch
```

2. Start the rebase

```bash
git rebase origin/main
```

<img width="792" height="334" alt="image" src="https://github.com/user-attachments/assets/f4bcd1c5-8be0-4e55-950e-b48a3099d328" />

3. Open your code editor (here, VS code) and click on "Resolve in Merge Editor"

<img width="1256" height="277" alt="image" src="https://github.com/user-attachments/assets/7c5eb899-b613-4d3c-a8e3-94e95548932b" />

4. Fix conflicts and validate with the button "Complete Merge"

<img width="1374" height="391" alt="image" src="https://github.com/user-attachments/assets/c719f028-173b-4a4c-8ed0-f8e6feee90fa" />

> [!TIP]
> You can do this or check if all has been added with `git status` and `git add <...>`.

5. Validate changes

```bash
git rebase --continue
```

6. You have to replay the commit, so you must give a name to the commit. Git suggests the old name and it is well, so do `Esc` and `Ctrl + X`

<img width="615" height="339" alt="image" src="https://github.com/user-attachments/assets/a158be46-5e9c-4c40-be5e-1c031708bd22" />

7. Restart step 3 until all commits are processed

8. Push your modifications

You had conflicts, so try to do
```bash
git push
```

but you should have an error message similar to:

<img width="702" height="174" alt="image" src="https://github.com/user-attachments/assets/caf441f3-2807-4784-be8f-c4ee2a1dd7d2" />

So, force the push with

```bash
git push --force-with-lease
```

> [!WARNING]  
> This command overwrites the old code with your own, even if there are conflicts. If you're not completely sure what you are doing or have any doubts, ask a mate for help !

You should have an error message similar to:

<img width="616" height="208" alt="image" src="https://github.com/user-attachments/assets/f3eaa602-afbd-4e51-aeba-21f869e21ea6" />

# Rebase on the main branch.

You can push on main with the button "Confirm rebase and merge":

<img width="927" height="395" alt="image" src="https://github.com/user-attachments/assets/32cfa9b0-5984-4301-b9e1-29d4a92fb852" />

> [!TIP]
> if the button is disabled, you have forgotten a step like the number of reviews required or conflicts not resolved.

To finish, you can remove your branch in GitHub and in your local workspace.
