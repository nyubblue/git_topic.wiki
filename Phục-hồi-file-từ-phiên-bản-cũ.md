Giả sử có file index.html, muốn phục hồi nó về phiên bản ở commit có mã hash là HASH, thì thực hiện:

git checkout HASH index.html
Nếu bạn muốn phục hồi nội dung từ index (staging nếu có, nếu không từ commit cuối) thì đơn giản là

git checkout index.html
Phục hồi nhiều file, ví dụ *.html từ index (staging nếu có, nếu không từ commit cuối)

git checkout -- *.html
Có thể thực hiện với tất cả các file bằng

git checkout -- .