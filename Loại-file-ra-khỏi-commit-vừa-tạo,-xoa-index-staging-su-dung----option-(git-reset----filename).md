#the first command will revert commit with HEAD~1 then return working directory.
>git reset HEAD~1 -- path/to/file
#the second will rename commit and ignore the reverted file , then recommit again.
>git commit --amend --no-edit