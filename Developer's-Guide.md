# Working with Tech@hub project

1. [Pull Down the project/clone for the first time](https://github.com/Tech-Nc-State/tech-at-hub/wiki/Developer's-Guide#pull-down-the-projectclone-for-the-first-time)
2. [Create a branch](https://github.com/Tech-Nc-State/tech-at-hub/wiki/Developer's-Guide#create-a-branch)
3. [Push changes to the created branch](https://github.com/Tech-Nc-State/tech-at-hub/wiki/Developer's-Guide#push-changes)
4. [Create a Pull request](https://github.com/Tech-Nc-State/tech-at-hub/wiki/Developer's-Guide#create-a-pull-request)
6. [Merge!!](https://github.com/Tech-Nc-State/tech-at-hub/wiki/Developer's-Guide#merge)

## Pull down the project/clone for the first time
Before starting to contribute, first, make sure the project is cloned.  
  - Cloning a repo: from the command line use ```git clone https://github.com/Tech-Nc-State/tech-at-hub.git```.  

If the repo is already cloned, before beginning git pull the main branch using ```git pull```.  
This will ensure that all code that was updated by others is pulled down on the local machine so that there are no merge conflicts when pushing your code.
  - Merge Conflicts: conflicts when code from multiple users overlaps and GitHub does not know which code to keep and which to discard.  
## Create a branch  
Branches are used when multiple people are contributing to the same project. Branches are parallel versions of a repository that allow for the development of features or fixes without affecting the main codebase. When a user is done making changes, they can add their branch (merge) to the main codebase.
  - To create a branch from the command line, use ```git branch <branch name>```
  - To switch to a new branch from the command line, use ```git checkout <branch name>```
  - To create a new branch and switch to it automatically, use ```git checkout -b <branch name>```  

Adding your code to a branch you create and push to the repo.
## Push Changes  
After writing your code it is time to push to the repo. Pushing changes enables the local changes in your branch to be added to the repo in Github. It is _**absolutely essential**_ that code is pushed to a new branch or an existing one and not the main branch. GitHub is a version control system where multiple users can work on the same project while keeping track of different versions of the projects developed by adding to the project. To push there are three main steps needed, HOWEVER, be sure to be on the branch you created or are working from not MAIN.
  - Adding to the staging area
    - This adds your changes to the staging area locally and can be done using ```git add <file name>``` or ```git add .``` to add all files.
  - committing to the local machine
    - This commits changes to your local repository that exits on your machine. This is done using ```git commit -m "<commit message to describe changes>"```
  - Pushing to the remote repository 
    - This push code from the local repo to the remote repo on GitHub, which is done using ```git push```  

Common Workflow for how git works!
![](https://uidaholib.github.io/get-git/images/workflow.png)
## Create a Pull Request  
It is time to merge your code into the main branch so that it is part of the production codebase that is visible externally to other users of the service. Before conducting a pull request, test your changes thoroughly to ensure no tests are failing and the previous working code still works. 
  - In GitHub, in the Tech@Hub repo, there is a tab for ```Pull Requests```
  - In the ```Pull Requests `` tab, click on ```New Pull Request``` and select the branches you want to merge into. The first branch in the top left is the branch to merge into and the second branch should be your branch with changes. 
  - Fix any merge conflicts that might have occurred. This can be done by clicking the ```merge conflicts `` button if there are any and editing code so that conflicts (overlaps in code) are gone. 
    - The ```>>>``` arrow indicates code that you are trying to merge and ```<<<``` indicates code that is overlapping with what you are trying to merge. Edit the code to fix the issue and keep elements that are needed. If you are unsure of what changes to keep and what to remove, get the merge conflict reviewed by a lead or a team member.
  - GitHub will not let you merge your branch until you get approval from team members. Get one other member with appropriate access rights to review your code.
  - Once your code has been approved get ready to merge.
## Merge!!
Merge your code after the approval. However, make sure that tests in the main branch still pass with your code added to it. Once the tests pass and nothing else is broken within the main project, you are all set. Your code is now part of the project!!!
  





