# Index
> Create a Remote Repository.

> Working With Remote Repositories.

***

# Create a Remote Repository.

### Add the remote definition to your local repository.

Let's assume you already created a new Repository.
Mine is: https://github.com/InstitutAlmata/M6WorkSpace

![1](https://user-images.githubusercontent.com/54844426/96017810-ba3f2000-0e4a-11eb-8885-ad6aeac1ec69.png)

* $ pwd

![2](https://user-images.githubusercontent.com/54844426/96018645-d1cad880-0e4b-11eb-926c-6059be77fa98.png)

You should've initialized this directory with **git init**.

* $ git remote -v

![3](https://user-images.githubusercontent.com/54844426/96018653-d3949c00-0e4b-11eb-87ff-d38cad783cb8.png)

I already have added the origin branch, the command line to do so is:

![4](https://user-images.githubusercontent.com/54844426/96018658-d4c5c900-0e4b-11eb-8c93-cb9f6311906f.png)

Now try to push.

### Pushing your repository to GitHub.

* $ git push -u origin master

![5](https://user-images.githubusercontent.com/54844426/96018663-d5f6f600-0e4b-11eb-9c8f-faf6ee9638da.png)


***

# Working with remote repositories.

### Pushing your changes to the remote.

I have modified a file named "pagina.html" you can create your own file and write whatever in it.

Now try **git status** to check possible changes to files on your directory.

* $ git status

![6](https://user-images.githubusercontent.com/54844426/96019385-bf9d6a00-0e4c-11eb-9f86-a5bd8d99304d.png)

### Pushing your changes to the remote.

* $ git push origin master

![7](https://user-images.githubusercontent.com/54844426/96019530-f1163580-0e4c-11eb-906a-67ca95b933fe.png)

### Updating your local copy of the remote branches.

* $ git fetch origin

![8](https://user-images.githubusercontent.com/54844426/96020337-28391680-0e4e-11eb-9f9a-5dda424d36bd.png)

### Has something changed?

* $ git status

![9](https://user-images.githubusercontent.com/54844426/96020343-2a9b7080-0e4e-11eb-9305-e15216df5f91.png)

### Look at what has changed.

$ * git diff origin/master

![10](https://user-images.githubusercontent.com/54844426/96020346-2bcc9d80-0e4e-11eb-9976-0a6982eb9d13.png)

### Merging the remote branch into your local branch.

* $ git merge origin/master

![11](https://user-images.githubusercontent.com/54844426/96020349-2cfdca80-0e4e-11eb-8118-b9c0a080ee54.png)