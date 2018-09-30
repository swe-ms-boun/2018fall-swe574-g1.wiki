Here are the software development tools that are used in the project.

## Source Control

### Git

Git is the most common free and open source distributed version control system today. In 2005, the Linux development community develop their own VCS tool by the help of their knowledge on BitKeeper. The aims of this new tool were as follows:

* Speed
* Simple Design
* Branching (non-linear development)
* Distribution
* Fit to large projects

Comparing to other VCSs system, Git doesn't store information as a list of file-based changes. Instead, it uses snapshots of a miniature filesystem. 

Git has a great documentation and a community behind. It may be a little bit confusing for beginners. But making some practice would help to learn basic git commands much faster. Git can be used over command-line which is terminal for UNIX based systems or Git Bash on Windows, or from its GUI application. Also there is good tool named Sourcetree to use over a GUI based desktop application which is good. But from my point of view, using it over command-line can be more helpful to adapt git commands quickly. 

**Some important git commands are as follows:**
* **git init:** Creates a new repository on local machine
* **git clone /path/to/repository:** Check out a repository
* **git add <filename>:** Add files to next 
* **git commit -m "Commit message":** Commiting the changes
* **git push origin <branchname>:** Pushes the commit(s) to the specified branch
* **git status:** Shows the status of working set
* **git checkout -b <branchname>:** Creates a new branch and switch to it
* **git checkout <branchname>:** Switch to an existing branch
* **git pull:** Update local repository with remote changes 
* **git diff:** Shows what's changed on repository
* **git merge <branchname>:** Merging a branch into current working branch

**The project follows Git Branching Rules under Wiki:**\
[Git Branching Rules](https://github.com/swe-ms-boun/2018fall-swe574-g1/wiki/Git-Branching)