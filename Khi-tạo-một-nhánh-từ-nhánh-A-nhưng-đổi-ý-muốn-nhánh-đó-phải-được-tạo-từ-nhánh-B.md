Giả sử nhánh cần tạo là C


Cách 1: Cách nghĩ tới đầu tiên là xóa nhánh đó đi `git branch -d <branch_name>` hoặc `git branch -D <branch_name>`

`The -d option stands for --delete, which would delete the local branch, only if you have already pushed and merged it with your remote branches.`
`The -D option stands for --delete --force, which deletes the branch regardless of its push and merge status, so be careful using this one!`

Sau đó checkout sang nhánh B và tạo nhánh C

Cách 2 nhanh hơn: Ta checkout sang nhánh B sao đó sử dụng `git checkout -B <branch_name>`