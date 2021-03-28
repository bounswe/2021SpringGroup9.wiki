<img src="https://git-scm.com/images/logos/downloads/Git-Logo-2Color.png" width="250" height="100">

# What is Git? 


# Useful Git Commands

There are basically two labels: **HEAD** and **BRANCH**
`git init`: initialize an empty git repository in the directory

`git clone <url>`: clone an existing repository into the directory

`git add <filename>`: writes the file into the repository

`git commit`: creates a commit object with an ID and labels it (**head** & **branch**)

`git branch <branchname>`: label a new branch

`git checkout <branchname>`: switch to the new branch (move **HEAD** label to the new branch where commits to the repository will go)

`git merge <branchname>`: merge <branchname> with the current parent branch

`git reset --hard HEAD^`: move the **BRANCH** label back to HEAD-1 (back to prev commit)
# Videos
## [Tech Talk: Linus Torvalds on git](https://www.youtube.com/watch?v=4XpnKHJAok8) (1h 10m)
An old but informative tech talk. 
* Fundamental ideas behind Git.
* Comparison of Git with other similar systems.
* Advantages of the distributed approach in version control systems.
* Some best practices for using Git.