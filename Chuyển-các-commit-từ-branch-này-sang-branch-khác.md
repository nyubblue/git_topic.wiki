Context:
    `master A - B - C - D - E`

Expect:
newbranch     C - D - E
             /
master A - B 


#In case there is already that branch
`git checkout existingbranch`

`git merge master         # Bring the commits here`

`git checkout master`

`git reset --keep HEAD~3  # Move master back by 3 commits.`

`git checkout existingbranch`

#In case you want to cut the other 3 commits to a new branch
`git branch newbranch      # Create a new branch, containing all current commits`

`git reset --keep HEAD~3   # Move master back by 3 commits (Make sure you know how many commits you need to go back)`

`git checkout newbranch    # Go to the new branch that still has the desired commits`

`# Warning: after this it's not safe to do a rebase in newbranch without extra care.`


***có thể thực hiện n lần cherry-pick***
Giả sử ta ta có

C commit: 9aa1233

D commit: 453ac3d

E commit: 612ecb3

Thì ta có thể sử dụng

`git checkout newbranch`

`git cherry-pick 612ecb3~1..9aa1233`    # or run 3 command `git cherry-pick 9aa1233 `, `git cherry-pick 453ac3d` , `git cherry-pick 612ecb3`

`# git cherry-pick applies those three commits to newbranch.`
