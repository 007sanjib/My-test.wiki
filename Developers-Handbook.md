

# Day-to-day Operation for Developers 

## Check out (download) Code from Git Repo

1. Please follow the installation of Git Bash (GIT CLI) [GIT Bash initial configuration](https://github.prodlb.travp.net/bi/cf_bi_maas_router/wiki/technical-knowledge)

2. Please refer following diagram:

[Conceptual Diagram on Git repositories and branches](https://github.prodlb.travp.net/bi/cf_bi_maas_router/blob/master/files/Conceptual-diagram-on-Git-Repo.pdf "Git Repo")


In Git Bash, please follow the steps 
****
`$ cd /c/Sanjib/Workspace_Github/cf_bi_maas_router`
`###### please use your workspace folder`

`$ git init`
`###### Reinitialized existing Git repository in C:/Sanjib/Workspace_Github/cf_bi_maas_router/.git/`

`$ git checkout -b develop`
`###### Create local branch called develop. The option -b in the command wont be required once the local branch is created for the first time, then this command will help to switch branch.` 

`$ git branch --set-upstream-to origin/develop develop`
`###### Setup remote branch origin/develop as upstream of your local branch`

`$ git pull`
`###### download all code from remote branch origin/develop`

`$ git add .`
`###### adds all files to local repository`

`$ git checkout -b <trv-id->-myFeature`
`###### Create local branch with your AD account of Travelers, which will by default take the code from local branch develop. The option -b in the command wont be required once the local branch is created for the first time, then this command will help to switch branch without -b. Always use this branch to work locally in your workspace.` 

`$ git add .`
`###### adds all files to local repository`

`$ git status`
`###### check that if your local branch is up to date.`

`$ git branch --set-upstream-to origin/develop <trv-id->-myFeature`
`###### Setup remote branch origin/develop as upstream of your local branch. This will be required first time only. This will help in git pull command to merge the remote origin/develop with local changes in workspace. Prior to git pull, please use git status command to see the possible merges and differences.`

**The merged code in local must be tested before pushing to remote repository.**

## Check in (upload) Code into Git Repo

1. Please make sure your local code is compiling and running as expected.
2. Open Git Bash and follow the commands below

`$ cd /c/Sanjib/Workspace_Github/cf_bi_maas_router`
`###### please use your workspace folder`

`$ git init`
`###### Reinitialized existing Git repository in C:/Sanjib/Workspace_Github/cf_bi_maas_router/.git/`

`$ git checkout <trv-id->-myFeature`
`###### Switch to local branch called <trv-id->-myFeature.` 

`$ git add .`
`###### adds all changed files to local repository`

`$ git status`
`###### check that if your local branch is up to date. See the possible merges and differences between file-system and local Git Repo.`

`$ git pull`
`###### fetch and merge all changed files from remote branch origin/<trv-id->-myFeature to local repository branch <trv-id->-myFeature`

**PLEASE COMPILE AND TEST IN DEVELOPER's LOCAL AGAIN.**

`$ git commit -m "This comment describes the changes I am committing to local repository"`
`###### commits all changed files to local repository branch <trv-id->-myFeature.`

`$ git push origin <trv-id->-myFeature `
`###### pushes all changes files to remote repository branch <trv-id->-myFeature. This will save a merged copy of your code remotely`

3. Please login to Gihub repository through web browser. You should be able to see last commit in your branch (remote).

4. Please click Pull Request, and select merge from branch "<trv-id->-myFeature" to branch "develop". You can assign the request to yourself and complete. If any other developer has committed code into branch "develop" meanwhile, you would see merge difference and would be able to resolve through web UI. If in doubt, please pull the "develop" branch in your local and test again.

5. Please click Pull Request, and select merge from branch "develop" to branch "release-pipeline-1.0". Please assign the request to SCM co-ordinator such as "sbasu5@travelers.com", and inform to kick off DevOps pipeline. 
  

# What are Git Branches present 

https://github.prodlb.travp.net/bi/cf_bi_maas_router/branches

## master : 
The tested Code that was last deployed in Production. This would help create a hotfix branch for Production bug-fix.
## release-pipeline-1.0 : 
The code ready for DevOps pipeline deployment into various Environment, and QA testing subsequently. Normally QA and Release engineering team owns this branch.
## developer :
All developers code are merged into this branch. Code Review, Code Scan, Code Unit Testing activities are performed in this branch.
## ******-myFeature :
Unit tested Code of individual developers are kept in this branch as a backup of local, and staged for merging with other developers code.



For more info, please refer:
[GIT Branch Model](https://nvie.com/posts/a-successful-git-branching-model/)

    



