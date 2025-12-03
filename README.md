# GitHub_CheatSheet

## Git Command Cheatsheet

This cheatsheet summarizes commonly used Git commands.

### Basic Commands

| Command | Description |
| --- | --- |
| `git init` | Initializes a new Git repository. |
| `git clone <repository>` | Clones a repository onto your local machine. |
| `git add <file>` | Adds a file to the staging area. |
| `git add .` | Adds all new and modified files to the staging area. |
| `git commit -m "<message>"` | Commits the staged changes with a message. |
| `git status` | Shows the status of changes as untracked, modified, or staged. |
| `git log` | Shows the commit history. |
| `git push` | Pushes committed changes to a remote repository. |
| `git pull` | Fetches and merges changes from the remote repository. |
| `git remote -v` | Shows the remote repositories. |

### Branching

| Command | Description |
| --- | --- |
| `git branch` | Lists all of the branches in your repository. |
| `git branch <branch_name>` | Creates a new branch. |
| `git checkout <branch_name>` | Switches to the specified branch. |
| `git merge <branch_name>` | Merges the specified branch into the current branch. |
| `git branch -d <branch_name>` | Deletes the specified branch. |

### Stashing

| Command | Description |
| --- | --- |
| `git stash` | Temporarily stores all modified tracked files. |
| `git stash pop` | Restores the most recently stashed files. |
| `git stash list` | Lists all stashed changesets. |
| `git stash drop` | Discards the most recently stashed changeset. |

### Advanced Commands

| Command | Description |
| --- | --- |
| `git rebase <base>` | Re-applies commits on top of another base tip. |
| `git cherry-pick <commit>` | Applies the changes introduced in some existing commit. |
| `git revert <commit>` | Reverts some existing commits. |
| `git reset --hard <commit>` | Resets the current branch tip to a specified commit. |
| `git reflog` | Shows a log of changes to the local repository's HEAD. |
| `git bisect start` | Starts a binary search to find the commit that introduced a bug. |

### Tags

| Command | Description |
| --- | --- |
| `git tag` | Lists all tags. |
| `git tag <tag_name>` | Creates a new tag. |
| `git push --tags` | Pushes all tags to the remote repository. |

### Configuration

| Command | Description |
| --- | --- |
| `git config --global user.name "<name>"` | Sets the user name for all repositories. |
| `git config --global user.email "<email>"` | Sets the user email for all repositories. |
| `git config --global color.ui auto` | Enables helpful colorization of command-line output. |

### Diffing

| Command | Description |
| --- | --- |
| `git diff` | Shows changes between commits, commit and working tree, etc. |
| `git diff --staged` | Shows changes between the staging area and the last commit. |

### .gitignore

| Command | Description |
| --- | --- |
| `*.log` | Ignores all files with the .log extension. |
| `build/` | Ignores the entire build directory. |
| `!/important.log` | Excludes a specific file from being ignored. |

### Submodules

| Command | Description |
| --- | --- |
| `git submodule add <repository> <path>` | Adds a new submodule. |
| `git submodule init` | Initializes the submodules. |
| `git submodule update` | Updates the submodules to the latest commit. |

### Rewriting History

| Command | Description |
| --- | --- |
| `git commit --amend` | Amends the last commit. |
| `git rebase -i HEAD~<n>` | Interactively rebase the last n commits. |
| `git filter-branch --tree-filter 'rm -f <file>' HEAD` | Removes a file from every commit. |
