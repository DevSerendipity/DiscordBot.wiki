* mkdir [name] creating a directory
* echo "Put any content here" >> Newfile.txt
* clear clears the history of commands
* git init intializing an empty git repository
* git status to check the status of the directory to see what is happening with files
* git add adds the file to the repository 2 ways git add [name of file] or git add .(. means all files)
* git commit -m "message" once we stage the file(git add..) than we commit the changes to the repo
* git remote add origin <url to repo > syncing the repo and we are pushing changes to repo
* git push origin <branch-name> pushing changes to a branch
* git clone <url of repo>
* ls shows the files in the directory
* git pull origin or upstream master and you can also git pull <url or link>- pulls the new changes made in the repo
* git branch <new branch name> creates a new branch
* git branch -D <branch Name> deletes a branch
* git branch lists all the branches
* git checkout <branch name> switches in between branches [branches are isolated and changes to one does not mean another will have the changes]
* git log - checking the log for all commits details made in your branch
* git stash - git stash temporarily stashes changes you've made to your working copy so you can work on something else, and then come back and re-apply them later on. Stashing is handy if you need to quickly switch context and work on something else, but you're mid-way through a code change and aren't quite ready to commit.
* git stash -u - stashes un-tracked files
* git stash pop - takes a stashed change, removes it from the “stash stack”, and applies it to your current working tree
* git revert <commit-id> -reverting a commit to a previous version [commit id obtained from git log and take the commit numbers]
* git diff <commit-id of version x><commit-id of version y> difference between 2 branches 
* git log --stat is the most detailed log
* git reset HEAD <java file> un stages the changes
* git log --oneline shows us commit messages in one line
* cat < java file > allows us to see and change the code in the file
  