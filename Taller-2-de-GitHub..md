# Index.
> Introduction to Branching.

> Merging branches.

> Branch Management.

> Working with Older Versions of the Repo.


***

# Introduction to Branching.

### Branch definition.

* $ git log --oneline

file:///home/gs/Escriptori/M6/Captures%20Taller%20II/1.png

### Creating a new branch.

* $ git branch devel

### HEAD pointer

* $ git log --oneline --decorate

### Switching branches.

* $ git checkout devel

### Switching branches

* $ git log --oneline --decorate


***

# Merging branches.

### Making changes to devel branch.

* $ emacs showing_log.md
* git add showing_log.md
* git commit -m "Add showing_log"

* git log --oneline --decorate

### Switching back to master.

* $ git checkout master

### Merge devel into master: Fast-forward.

* $ git merge devel

### Delete branch devel

* $ git branch -d devel

### Another merging situation

* $ git log --all --decorate --oneline --graph

### Make changes in master branch.

* $ emacs config.md
* $ git add config.md
* $ git commit -m "Add config.md"

### Branches master and devel have diverged.

* $ git log --all --decorate --oneline --graph

### Merging devel into master: recursive strategy

* $ git merge devel

* Merge made by the "recursive" strategy.

### Git created a merge commit - git log

* $ git log --all --decorate --oneline --graph

### Another situation - Let's start over again

* $ git log --all --decorate --oneline --graph

### Merging conflict

* $ git checkout master
* $ git merge devel

* $ git show ccfc --name-only
* $ git show 7b74c --name-only

### Loot at index.md

* $ cat index.md

### Conflict resolution

Edit index.md to resolve the conflict
* $ emacs index.md

Tell Git that you have resolved the conflict
* $ git add index.md

### Commit

Commit
* $ git commit

A vim window opens with the message


***

# Branch Management

### Listing all the local branches.

* $ git branch

### Listing all the local branches with last commit.

* $ git branch -v

### Listing merged status of branches.

Merged branches
* $ git branch --merged

Branches that have not been merged
* $ git checkout -b new_branch

* $ date > newfile.md
* $ git add newfile.md
* $ git commit -m "Add a newfile"

* $ git checkout master
* $ git branch --no-merged

### Deleting unmerged branches.

* $ git branch -d new-branch
* $ git branch -D new_branch


***

# Inspecting Changes

### git diff

* $ git log --oneline

* $ git diff text.txt

### Other useful git diff variations.

Looking at the changes in one file between commits:
* git commit old_commit..new_commit filename

Comparing commits:
* git diff old_commit..new_commit

Using **HEAD** to get the latest commit:
* git diff new_commit..HEAD

### git show: Showing the changes in commit.

* $ git show new_commit
* $ git show new_commit filename.txt


***

# Working wit Older Versions of the Repo.

### git checkout <commit>.

* $ git log --oneline

* $ git checkout new_commit

### Detached HEAD.

* $ git branch

* $ git diff HEAD..master newfile.txt

### What can you do in detached HEAD state?

* Run the code.
* Compile the code.
* For instance, to go back in history to find out when a bug was introduced.
* You can commit.
  * Those commits won't change the code in the branch master.
  * But they won't be saved as such.

### Switching back to branch master.

* $ git branch

* $ git checkout master

* $ git branch
If you don't create a new branch, the detached HEAD state disappears.

### Creating a new branch from the detached HEAD state.

If you want to keep changes you make in the detached HEAD state, you need to create a new branch, otherwise your changes to the detached HEAD state will be lost.

* $ git checkout new_commit

* $ git branch

* $ git checkout -b old_version

* $ git branch

Think of "git checkout <commit>" as a way to look at previous commits and see what has changed.

### Reverting one file to old version.

* $ git checkout old_commit newfile.txt
* $ git status

To keep the changes, you need to create a new commit.

* $ git commit -m "Revert newfile.txt to commit old_commit."




