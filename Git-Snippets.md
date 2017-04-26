# Git Snippets
## Track all remote Branches
    for remote in `git branch -r `; do git branch --track ${remote#origin/} $remote; done

${remote#origin/} will remove the "origin/" prefix in Branch Name

### Delete all local Branches
    for remote in `git branch -r `; do git branch -d ${remote#origin/} $remote; done

## Reset all local commits to Origin State, i.e. in master Branch
    git reset --hard origin/master