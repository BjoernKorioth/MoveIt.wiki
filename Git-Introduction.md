# Git Intro
A more in depth tutorial can be found [here](https://www.atlassian.com/git).

## Installation
Go and get Git [here](https://git-scm.com/downloads).

This is the CLI version (usable from the console only). There are only plenty of GUI versions that make it easier to use Git.

I can recommend the GitHub GUI client. Get it from [here](https://desktop.github.com).

## What is Git?
Git is version control system. That is, it manages different version of files that can result from you changing the files or even different working remotely on the files, where every one has her/his own version.

## Git Components
Git is based on several concepts, which will be explained in the following.

### 1. Repository: Setting up your project
Think of a repository like a project. It has a subject and some content. The content is your project folder.

When you just create a folder and put some files in it, Git is not involved yet. When you initialize a repository in that folder, Git prepares to track the files in this folder (but does not look at the files yet). If the repository is initialized, Git creates a .git folder to store some configuration that is specific to this project (like the name of it, external connections, etc.).

### 2. Commit: Saving a state
When you initialized a repository in a folder, Git doesn't track the files yet. That means you can work on files and will not see any history/previous versions.

You have to "create" a version yourself. That is, you create a commit, which  is a snapshot of your project.

A commit is always based on some previous commit, so that they form a chain, a timeline, a history of however you want to call it. You can easily jump back and forth between commits. But keep in mind, that if you made changes and haven't commited them yet, jumping back might discard those changes (don't worry, Git will warn you before).

Other than that, if you commited some changes, they are safely stored. You can delete all files or change them any way you like. By just going back to that commit, you can restore your project's state at exactly that point in time.

### 3. Branches: Creating different versions
As previously mentioned, commits create a timeline. But this does not need to be linear. You can have branches, which are different, well, branches of your timeline. A branch is for example if two people started from the same commit, but now want to work on different parts of the project. Each one is chaning only the file he/she is working on. As a result, there are two versions of the project, both based on the same initial state, but with different changes. 

To be able to work on two versions of the project, you must create two branches (one branch is there by default, so you only have to create a new one for the second version). You can then add commits to each version and if you like unify them in the end, by "merging" them together. More on that later.

### 4. Push and Pull to Remotes: Collaborating with others
So commits and branches are the essential parts of how Git keeps track of files. You can have commits and branches just locally on your machine, but having them on different computers is what is the case in practice. If many developers work on the same project, they need some central place to store the project. This can be GitHub or any other repository hosting service, which we call remote server or just remote.

If multiple people now work on the same project, they first "clone" the remote repository e.g. on GitHub. When they now work on the files and create a create a commit, the commit is only stored locally and not sent back to remote server. You can do whatever crazy stuff you like, mess up the whole project and the remote is still intact. When you created something valuable, like implementing a new feature, you can explicitly say that you want to send your state back to the remote. This is called pushing.

The opposite is pulling. If you've pushed some changes back to the remote repository, the other developers will not know about it until they ask the remote for the new repository state. This is called pulling. So they go and pull the updates from the remote repository and then make their own changes and commit them locally and push those commits then back to the server.