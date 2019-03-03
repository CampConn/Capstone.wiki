## Case 1 - Independent Project

In this case, workflow is really simple because all progress will be linear.
However, while this run down is accurate, it is a good workflow to do
feature branches if your project multiple features.
E.g. Main branch A will only be updated when feature 1 on branch B is complete
and ready to merge.

Create a new branch following the issue naming convention.

* **git branch issue-#XXXX**

Ensure you are making changes on that branch.

* **git checkout issue-#XXXX**

As you make changes, don't be afraid to commit.

* **git add .** (I prefer to commit changes one at a time but thats just me; `git add <path to file>` -Jorge )
* **git commit -m "My commit message describing my changes."**

It's also a good to backup your changes on github every once in a while.

* **git push**
* (**OR git push origin issue-#XXXX**)
* (_Note, you will have to set your upstream so you're pushing to your server-side branch_
_and not the server-side dev._)
* **(git push --set-upstream origin issue-#XXXX**)

Finally, you're ready to do a pull request and get your project reviewed.


## Case 2 - Group Project

Working with people on the same project creates many potential conflicts as
progress is no longer linear. In order to avoid collision and workflow issues as
much as possible, you should follow this workflow.

Agree on a main branch that everyone will contribute to.

* **git branch issue-#XXXX**

Ensure you are on that branch before proceeding.

* **git checkout issue-#XXXX**

Make a personal sub branch.

* **git branch issue-#XXXXaa**
* **git checkout issue-#XXXXaa**
* (_Replace aa with your first last initial._)

Commit often because you never know.

* **git add .**
* **git commit -m "Message describing changes."**

Once you've finished working on your feature and it's ready to be merged into the main
issue branch, you need to make sure you have everyone's live changes first.
E.g. if someone has changed the main branch before you, you'll need to integrate those
changes into your branch to avoid putting merge conflicts into live code.

* (_Ensure you're on your group branch_)
* **git checkout issue-#XXXX**
* **git pull**
* (_Or **git pull origin issue-#XXXX**_)
* (_Ensure you're on your own branch_)
* **git checkout issue-#XXXXaa**
* **git merge issue-#XXXX**

More likely than not there will be merge conflicts. Unfortunately, this requires manual
resolution. Find inline code with conflicts and/or new/old files and resolve any issues
until it's back into complete working order. Then you're ready to commit those changes.

* **git add .**
* **git commit -m "Merge conflict resolution."**

Then you're ready to push your local branch and do a pull request.

* **git push**