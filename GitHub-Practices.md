# Branches
The `main` branch contains all the latest code changes. To get the latest, `git pull` when you are checked into `main`, or `git fetch origin` if you are in another branch, then `git merge main` to get the latest main code into your branch.

## Creating branches
`git checkout -b my-branch-name` will create a new branch to duplicate your current branch, and any changes you may have made. 

Try to name your branch something related to the change you are making, preferably with your name or what type of change it is (feat, bug fix, ux, etc), like these:

![image](https://github.com/135ze/WaterWho/assets/91142355/e0e22b12-3709-4d7b-a71f-0effa3efb441)

## Resolving merge conflicts
1. `git checkout <branch_name>`
2. `git fetch origin`
3. `git merge master`

Then, VSCode's `Source Control` tab should show the conflicting files in the top of the tab, which you can open, then choose `Resolve in Merge Editor` to fix. You can then push up your changes to your branch!

# Pull Requests
## Creating PRs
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

## Reviewing & Approving PRs
When you've been assigned to a PR as a reviewer, you should look over the code changes. You can comment on any line in the diff to `Start a review`,
![image](https://github.com/135ze/WaterWho/assets/91142355/efc37c97-7c92-4144-9fb7-0d8a6ece748d)

Then, you can add additional comments to other lines to your review:

![image](https://github.com/135ze/WaterWho/assets/91142355/2aa839b7-a043-4b0e-9ecc-372dc75a6c89)

To finish your review, select `Finish your review` from the top of the tab. Be sure to choose what action to take - `Comment`, `Approve`, or `Request Changes`.

![image](https://github.com/135ze/WaterWho/assets/91142355/fa104b29-c031-4427-8825-413f2b8c7761)


## Merging PRs
After your PR has been approved, you can merge it into `main`. You can select squash and merge using the dropdown next to the merge button to combine all your commits into one.