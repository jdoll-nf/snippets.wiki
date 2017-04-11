# Git Snippets
## Track all remote Branches (shell)
    for remote in `git branch -r `; do git branch --track $remote; done