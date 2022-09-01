`git reset --hard ORIG_HEAD`


Cách trên cũng áp dụng được với rebase , hoặc không thì ta có lại sử dụng đến `git reflog `sau đó `git reset --head <commit_hash>` để tìm lại commit cuối cùng của branch trước khi merge hoặc rebase


Trong khi merge hay rebase nếu thấy không ổn hơi nhiều mà chán quá không muốn nữa thì dùng `git merge --abort` hay `git rebase -- abort` các bạn nhé.