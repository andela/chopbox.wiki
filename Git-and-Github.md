# Git Workflow
Here is a summary of our Git workflow which is a slight modification of [the workflow described here](http://nvie.com/posts/a-successful-git-branching-model/)   

You create a feature branch:
  
`$ git checkout -b feature/{feature-name} origin/staging`  


Push the feature branch to remote once completed, and the branch will be created on the remote (origin) i.e. our Github repo   

`$ git push origin feature/feature-name`  


Go to Github and send a pull request (against the staging branch) describing the changes you have made (summary of all the commits).   

The naming convention for each pull request will be: 
  
`[Chopbox  <Pivotal-Tracker-Story-ID>] Feature/Your Feature`   

Follow this with the description of the changes you made.

Once the changes have been made, you can now delete the feature branch:  
(a) On Remote:  

`$ git push origin --delete feature/feature-name`  


(b) And, on Local:  

`$ git branch --delete feature/feature-name`  


## Naming of the Branches
We will mainly have the following branches:  
* `master`
* `staging`
* Feature branches, which will adopt the naming convention `feature/<feature-name>`
* Hot Fix branches, which will adopt the naming convention `feature/hotfix-<feature-name>`

## Commit Messages
* Commit messages should be well-written and atomic giving description about changes made on that particular branch
* Make reference to the Pivotal Tracker Story ID in the commit message in this format:  
 `[Chopbox  <Pivotal-Tracker-Story-ID>] Commit Message Description`
