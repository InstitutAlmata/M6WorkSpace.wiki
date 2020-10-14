# Index.
> Introduction to Branching.

> Merging branches.

> Branch Management.

> Working with Older Versions of the Repo.


***

# Introduction to Branching.

### Branch definition.

* $ git log --oneline

![1](https://user-images.githubusercontent.com/54844426/96006080-67ab3700-0e3d-11eb-9285-84899d156ba0.png)

### Creating a new branch.

* $ git branch devel

![2](https://user-images.githubusercontent.com/54844426/96006169-7eea2480-0e3d-11eb-91a9-572d7fa92875.png)

### HEAD pointer

* $ git log --oneline --decorate

![3](https://user-images.githubusercontent.com/54844426/96006176-80b3e800-0e3d-11eb-9eca-01fd7f21cd94.png)

### Switching branches.

* $ git checkout devel

![4](https://user-images.githubusercontent.com/54844426/96006179-814c7e80-0e3d-11eb-9c60-86af0df1c86d.png)

### Switching branches

* $ git log --oneline --decorate

![5](https://user-images.githubusercontent.com/54844426/96006183-81e51500-0e3d-11eb-8c36-ea8a10ca9bfb.png)


***

# Merging branches.

### Making changes to devel branch.

* $ emacs showing_log.md

![6](https://user-images.githubusercontent.com/54844426/96006187-83164200-0e3d-11eb-84aa-66bd961a13a8.png)

* git add showing_log.md
* git commit -m "Add showing_log"

![7](https://user-images.githubusercontent.com/54844426/96006192-84476f00-0e3d-11eb-9b35-54dc28b48d90.png)

* git log --oneline --decorate

![8](https://user-images.githubusercontent.com/54844426/96006198-85789c00-0e3d-11eb-8e32-3c9f1f711991.png)

### Switching back to master.

* $ git checkout master

![9](https://user-images.githubusercontent.com/54844426/96006201-86a9c900-0e3d-11eb-8a10-e42aa9e1d599.png)

### Merge devel into master: Fast-forward.

* $ git merge devel

![10](https://user-images.githubusercontent.com/54844426/96006204-87425f80-0e3d-11eb-8211-f3b2a45dda8d.png)

### Delete branch devel

* $ git branch -d devel

### Another merging situation

* $ git log --all --decorate --oneline --graph

![11](https://user-images.githubusercontent.com/54844426/96008316-bbb71b00-0e3f-11eb-971b-79f87a892425.png)

### Make changes in master branch.

* $ emacs config.md

![12](https://user-images.githubusercontent.com/54844426/96008320-bce84800-0e3f-11eb-8af1-7838f85601c9.png)

* $ git add config.md
* $ git commit -m "Add config.md"

![13](https://user-images.githubusercontent.com/54844426/96008324-be197500-0e3f-11eb-812c-4bbfc0b77b28.png)

### Branches master and devel have diverged.

* $ git log --all --decorate --oneline --graph

![14](https://user-images.githubusercontent.com/54844426/96008332-bf4aa200-0e3f-11eb-9120-71250ec448c5.png)

### Merging devel into master: recursive strategy

* $ git merge devel

![15](https://user-images.githubusercontent.com/54844426/96008338-c07bcf00-0e3f-11eb-8438-aefce05f573e.png)

* Merge made by the "recursive" strategy.

### Git created a merge commit - git log

* $ git log --all --decorate --oneline --graph

![16](https://user-images.githubusercontent.com/54844426/96008341-c1acfc00-0e3f-11eb-9eb9-836d605fa965.png)


***

# Branch Management

### Listing all the local branches.

* $ git branch

![17](https://user-images.githubusercontent.com/54844426/96011864-ca073600-0e43-11eb-98b5-010561392575.png)

### Listing all the local branches with last commit.

* $ git branch -v

![18](https://user-images.githubusercontent.com/54844426/96011868-cb386300-0e43-11eb-8c7f-c782a04b2cfb.png)

### Listing merged status of branches.

Merged branches
* $ git branch --merged

![19](https://user-images.githubusercontent.com/54844426/96011875-cbd0f980-0e43-11eb-9da5-7c670e6a02be.png)

Branches that have not been merged
* $ git checkout -b new_branch

![20](https://user-images.githubusercontent.com/54844426/96012419-5f0a2f00-0e44-11eb-9e65-fd2cfd4f3a2c.png)

* $ date > newfile.md
* $ git add newfile.md
* $ git commit -m "Add a newfile"

![21](https://user-images.githubusercontent.com/54844426/96012430-603b5c00-0e44-11eb-8ea2-903c17740ced.png)

* $ git checkout master
* $ git branch --no-merged

![22](https://user-images.githubusercontent.com/54844426/96012432-616c8900-0e44-11eb-9044-2ecff82956aa.png)

### Deleting unmerged branches.

* $ git branch -d new-branch
* $ git branch -D new_branch

![23](https://user-images.githubusercontent.com/54844426/96012434-62051f80-0e44-11eb-9eae-70e750729b77.png)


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




