Lệnh git fetch
Lệnh git fetch tải về dữ liệu từ Remote Repo (các dữ liệu như các commit, các file, refs), dữ liệu tải về để bạn theo dõi sự thay đổi của remote, tuy nhiên tải về bằng git fetch nó chưa tích hợp thay đổi ngay local repository của bạn, mục đích để theo dõi các commit người khác đã cập nhật lên server, để có được thông thông tin khác nhau giữa remote và local

Tải về thông tin của tất cả các nhánh của remote có tên origin

git fetch origin
Hoặc

git fetch --all
Tải thông tin của một nhánh, ví dụ master của remote origin

git fetch origin master


Lệnh git pull
Lệnh git pull lấy về thông tin từ remote và cập nhật vào các nhánh của local repo.

Thi hành lệnh:

git pull
Hoặc chỉ rõ remote

git pull origin
Thì nó tải về thông tin và ngay lập tức merge cho nhánh đang làm việc, nó tương đương với lệnh

git fetch origin
git merge origin/master
Bạn có thể viết lại lịch sử commit của nhánh đang làm việc, cập nhật toàn bộ nhánh remote là base của nó thì thực hiện

git pull --rebase origin