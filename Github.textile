1. fetch new branch from remote.

git branch -r | grep "new_branch"
git fetch origin
git checkout --track origin/new_branch
git pull origin new_branch