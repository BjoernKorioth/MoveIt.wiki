# How to use Git

## First time setup
To set up the project for the first time, just clone the project using the following command:

```$ git clone https://github.com/BjoernKorioth/moveit```

## Making changes
If you want to work on something, follow these steps before you start:


### 1. Choose your branch
Firstly, check if there are any new branches on the remote:

```$ git fetch```

When you know want to work on a specific backlog item, enter the branch that corresponds to that item's label:

```$ git checkout yourBranchName```

If no branch exists yet, you can create one:

```$ git checkout -b yourBranchName```

### 2. Update your project
Before you start making changes, quickly update your project to the latest state of the remote repository:

```$ git pull```

### 3. Happy Coding!
Make sure to regularly commit your changes locally, to be able to jump back if something goes wrong.

It is advisable to create a commit every time some new lines of code are working.

To commit your changes, run the following command and insert a commit message describing, what you've done:

```$ git commit -m "Describe what you've done here"```

If you've create new files, you have to tell Git to track them by running:

```$ git add yourFile.txt```

## Publishing changes
If you're done working on something, publish your changes back to the remote, so everybody can see it. To do so, run the following command:

```$ git push origin yourBranchName```