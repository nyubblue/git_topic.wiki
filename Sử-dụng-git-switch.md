Lệnh này dùng để chuyển nhánh và có thể tạo nhánh mới, ví dụ chuyển về nhánh master

git switch master
Tạo nhánh mới, kích hoạt nhánh bắt đầu từ một commit có mã HASH

git switch -c ten-nhanh HASH
Hoặc tạo nhanh từ commit cuối

git switch -c ten-nhanh
Chuyển về làm việc tại nhánh tạm thời bắt đầu từ commit có mã HASH

git switch --detach HASH