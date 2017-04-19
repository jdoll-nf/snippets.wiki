# Git Snippets
## Track all remote Branches (shell)
    for remote in `git branch -r `; do git branch --track ${remote#origin/} $remote; done

${remote#origin/} will remove the "origin/" prefix in Branch Name