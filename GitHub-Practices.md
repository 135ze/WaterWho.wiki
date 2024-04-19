# Branches
The `main` branch contains all the latest code changes. To get the latest, `git pull` when you are checked into `main`, or `git fetch origin` if you are in another branch, then `git merge main` to get the latest main code into your branch.

## Creating branches
`git checkout -b my-branch-name` will create a new branch to duplicate your current branch, and any changes you may have made. 

Try to name your branch something related to the change you are making, preferably with your name or what type of change it is (feat, bug fix, ux, etc), like these:

![image](https://github.com/135ze/WaterWho/assets/91142355/e0e22b12-3709-4d7b-a71f-0effa3efb441)

## Resolving merge conflicts
1. `git checkout `branch_name`
2. `git fetch origin`
3. `git merge master`
Then, VSCode's `Source Control` tab should show the conflicting files in the top of the tab, which you can open, then choose `Resolve in Merge Editor` to fix. You can then push up your changes to your branch!

# Creating PRs
Once you've pushed up your branch, GitHub will detect it and prompt you to create a PR.

Please tag reviewers so they can approve your PR.

Front-End:
* christina
* jason
* jesse
* sophia
Back-End:
* sophia
* ansh

Everything and anything:
* ME (evelina)

If you're cool, you can attach the PR to the issue too:

![image](https://github.com/135ze/WaterWho/assets/91142355/af00856d-6812-498a-b725-26a6402d7c04)
