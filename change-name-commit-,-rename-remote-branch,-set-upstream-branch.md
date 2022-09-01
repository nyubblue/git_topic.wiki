1. change title of commit when has commited to the remote repository.
>git commit --amend
>perform change name of the commit

2. rename the branch name of remote branch at local:
>git branch -m old_branch new_branch
>git push origin --delete old_branch
>git push origin new_branch
#Reset the upstream branch for the new_name local branch
>git push origin -u new_branch
