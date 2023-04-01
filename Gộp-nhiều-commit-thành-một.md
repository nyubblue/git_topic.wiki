git rebase --interactive HEAD~N


VD: Gộp 3 commit mới nhất thành 1

git rebase -i HEAD~3
Danh sách 3 commit sẽ hiển thị như bên dưới.

![image](https://user-images.githubusercontent.com/43179688/229304689-9713697e-b8cc-40a5-aaec-1f432de1d8c8.png)


Giờ chúng ta gộp commit 3,2 vào 1 thì thay pick = s, còn muốn xóa thì thay pick = d.
Sau đó sửa tiếp message, nhưng message nào loại bỏ thì đặt dầu # ở đầu comment đó. Sau đó lưu lại

Cuối cùng là push thay đổi lên Git Server

git push origin