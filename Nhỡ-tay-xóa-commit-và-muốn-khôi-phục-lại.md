Khi bạn nhỡ tay `git reset --hard HEAD~1` và phát hiện ngay thì chỉ cần sử dụng ngay `git reset --hard HEAD@{1}`

Còn không thì hãy bình tĩnh xem lịch sử các commit bằng lệnh `git reflog` Sau đó tìm commit muốn phục và khôi phục bằng lệnh `git reset --hard <commit_hash>`