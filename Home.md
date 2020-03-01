# What is Git?
[Git](https://git-scm.com/) is a Version Control System (VCS).   
Version control is a system that records changes to files over time.   
* Can work offline.
* Free & open
* Collaborating with others is easy!
* Branching is easy!
* Branching is fast!
* Merging is easy!
* Git is fast.
* Git is flexible.

Git is a free and open source distributed version control system. The Git feature that really makes it stand apart from nearly every other SCM out there is its branching model.


# GitHub?
**GitHub** is a code hosting platform for version control and collaboration.  
 Is a web based Git repository. It provides a free and easy place to use Git, the cloud to store your code in, and it allows you to interact with other developers on Open Source projects.



Git allows and encourages you to have multiple local branches that can be entirely independent of each other.   
The creation, merging, and deletion of those lines of development takes seconds.

This means that you can do things like:

* **Frictionless Context Switching**. Create a branch to try out an idea, commit a few times, switch back to where you branched from, apply a patch, switch back to where you are experimenting, and merge it in.
* **Role-Based Codelines**. Have a branch that always contains only what goes to production, another that you merge work into for testing, and several smaller ones for day to day work.
* **Feature Based Workflow**. Create new branches for each new feature you're working on so you can seamlessly switch back and forth between them, then delete each branch when that feature gets merged into your main line.
* **Disposable Experimentation**. Create a branch to experiment in, realize it's not going to work, and just delete it - abandoning the work—with nobody else ever seeing it (even if you've pushed other branches in the meantime).

Notably, when you push to a remote repository, you do not have to push all of your branches. You can choose to share just one of your branches, a few of them, or all of them. This tends to free people to try new ideas without worrying about having to plan how and when they are going to merge it in or share it with others.

There are ways to accomplish some of this with other systems, but the work involved is much more difficult and error-prone. Git makes this process incredibly easy and it changes the way most developers work when they learn it.

### What is version control?
Version control is a system that helps developers track and manage changes to a software projects code. As projects grow, the need for version control becomes vital — especially in a collaborative project. We can work safely by using whats known as **branching** and **merging**.

**Branching** allows us to duplicate our source code (aka ‘the repository’), so we can safely make changes without affecting the entire project. Once the changes have been reviewed and approval is agreed upon, we merge our branch into the master to update our official code. If any bugs are identified— we have the option to revert back to our original code, as our changes have been tracked.





# GIT config
Sets configuration values for your user name, email, gpg key, preferred diff algorithm, file formats and more.
```SHELL
git config --global user.name “My name”

git config --global user.email “user@domain.com”
```


### User Name
Tell GIT who you are. Configure the author name and email address to be used with your commits.
```SHELL
git config --global user.name “My name”
```

### User Email
Tell GIT who you are.
```SHELL
git config --global user.email “user@domain.com”
```

# GIT init
Create an empty Git repository. The Git repository's settings, stored information, and more is stored in a directory (a folder) named “.git”.

Initializes a git repository – creates the initial .git directory in a new or in an existing project.

```SHELL
git init
```
	Initialized empty Git repository in /home/username/GIT/.git/


# GIT clone
Creates a GIT repository copy from a remote source. Also adds the original location as a remote so you can fetch from it again and push to it if you have permissions.
**Create a working copy of a local repository;**
```SHELL
git clone git@github.com:user/test.git 
git clone /path/to/repository
```
For a remote server, use:
```SHELL
git clone username@host:/path/to/repository
```


# GIT add
Adds files changes in your working directory to your index. Add one or more files to staging (index).
```SHELL
git add .

git add <filename>

git add *
```


# GIT rm
Removes files from your index and your working directory so they will not be tracked. 
```SHELL				
git rm filename
```


# GIT commit
Takes all of the changes written in the index, creates a new commit object pointing to it and sets the branch to point to that new commit. Commit changes to head (but not yet to the remote repository): 
```SHELL
				 						
git commit -m ‘committing added changes’
git commit -a -m ‘committing all changes, equals to git add and git commit’

git commit -m "Commit message"
```
Commit any files you've added with git add, and also commit any files you've changed since then:
```SHELL
git commit -a
```

# GIT status
Shows you the status of files in the index versus the working directory. It will list out files that are untracked (only in your working directory), modified (tracked but not yet updated in your index), and staged (added to your index and ready for committing). List the files you've changed and those you still need to add or commit:
```SHELL
				 						
git status
 
# On branch master #
# Initial commit #
# Untracked files: #
# (use "git add <file>..." to include in what will be committed) #
 
README
```

# GIT branch
List all the branches in your repo, and also tell you what branch you're currently in.
```SHELL
git branch
```
Lists existing branches, including remote branches if ‘-a’ is provided. Creates a new branch if a branch name is provided.
```SHELL				 						
git branch -a * master remotes/origin/master
```
Delete the feature branch:
```SHELL				 						
git branch -d <branchname>
```


# GIT Checkout
Switch from one branch to another.
```SHELL				 						
git checkout <branchname>
```

Create a new branch and switch to it:
```SHELL				 						
git checkout -b <branchname>
```

# GIT merge
Merges one or more branches into your current branch and automatically creates a new commit if there are no conflicts. 
```SHELL				 						
git merge newbranchversion
```

# GIT reset
Resets your index and working directory to the state of your last commit. Example:
```SHELL				 						
git reset --hard HEAD
```

# GIT tag
Tags a specific commit with a simple, human readable handle that never moves. Example:

```SHELL				 						
git tag -a v1.0 -m 'this is version 1.0 tag'
```

# GIT pull
Fetches the files from the remote repository and merges it with your local one. Example:
```SHELL				 						
git pull origin
```

# GIT push
Pushes all the modified local objects to the remote repository and advances its branches. Send changes to the master branch of your remote repository:
```SHELL				 						
git push origin master
```
Push the branch to your remote repository, so others can use it:
```SHELL				 						
git push origin <branchname>
```
Push all branches to your remote repository:
git push --all origin


# GIT remote
Shows all the remote versions of your repository. 	
```SHELL			 						
git remote origin
```

List all currently configured remote repositories:
```SHELL
git remote -v
```

# GIT remote add
If you haven't connected your local repository to a remote server, add the server to be able to push to it:
	
```SHELL			 						
git remote add origin <server>
```

# GIT log
Shows a listing of commits on a branch including the corresponding details. Example:
	
```SHELL			 						
git log commit
 
    84f241e8a0d768fb37ff7ad40e294b61a99a0abe Author: User <user@domain.com> Date: Mon May 3 09:24:05 2010 +0300 first commit
```

# GIT diff
Generates patch files or statistics of differences between paths or files in your git repository, or your index or your working directory. Example:
	
```SHELL		 						
git diff
```


# GIT archive
Creates a tar or zip file including the contents of a single tree from your repository. Example:
```SHELL		 						
git archive --format=zip master^ README >file.zip
```

# GIT gc
Garbage collector for your repository. Optimizes your repository. Should be run occasionally. Example:
	
```SHELL		 						
git gc
Counting objects: 7, done.
Delta compression using up to 2 threads.
Compressing objects: 100% (5/5), done.
Writing objects: 100% (7/7), done.
Total 7 (delta 1), reused 0 (delta 0)
```


# GIT fsck
Does an integrity check of the Git file system, identifying corrupted objects. Example:
```SHELL		 						
git fsck
```

# GIT prune
Removes objects that are no longer pointed to by any object in any reachable branch. Example:
```SHELL			 						
git prune
```