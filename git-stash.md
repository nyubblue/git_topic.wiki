Khi bạn đang làm dở một task và muốn chuyển sang một branch khác để làm việc gì đó, lúc này bạn không muốn chạy git reset --hard để loại bỏ những thay đổi đã được commit của bạn hoặc commit công việc đang làm dở thì đây là lúc lệnh git stash phát huy tác dụng của nó.


1. `git stash save "Message"`

**Lưu ý:** Lệnh này sẽ không lưu các file untracked

Git stash lưu những file không được theo dõi (untracked files):

`git stash save -u`

`or`

`git stash save --include-untracked`

2. `git stash list`
Khi dùng lệnh này bạn có thể xem lại danh sách các stash đã lưu lại

Nếu muốn xem cả nội dung của từng thay đổi thì thêm option -p
`git stash list -p`

hoặc xem nội dung cụ thể hơn nữa của lần thay đổi thứ 1

`git stash show stash@{1}`


3. `git stash apply`
Lấy stash cuối cùng

#apply stash có id là 1

`git stash apply stash@{1}`

4. `git stash pop` // lấy ra stash gần nhất và xóa nó khỏi danh sách

Lệnh này cũng như git stash apply nhưng khác biệt ở chỗ là nó sẽ xóa luôn cái stash đó ra khỏi danh sách các stash của bạn

#Chỉ định với id 
`git stash pop stash@{1}`


5. `git stash show`
Xem ngắn gọn những thay đổi của stash diff

#xem đầy đủ thay đổi
git stash show -p

6. `git stash branch <name>`

Tạo một branch mới từ stash gần nhất và xóa nó khỏi stash như pop

#chỉ định với id 
`git stash branch branch-draff stash@{1}`

7. `git stash clear`

Xoá toàn bộ stash bạn đang lưu trữ trong repo. nó có thể sẽ không revert lại được nên chú ý nhé!

8. `git stash drop`
Xóa đi stash gần nhất

#chỉ định stash với id
git stash drop stash@{id}





