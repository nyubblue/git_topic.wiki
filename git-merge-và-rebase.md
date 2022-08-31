1. "git merge" 
ví dụ ta merge nhánh fixbug vào nhánh master thì "git merge fixbug" sẽ thự hiện lấy các commit của master làm base commit và sau đó merge các commit của nhánh fixbug vào sau. => ko ghi lại lịch sử

hoặc ngược lại

![image](https://user-images.githubusercontent.com/43179688/187732623-78e286ca-e1eb-41ac-9354-87fb3dd2514d.png)


2. "git rebase" 
ví dụ Lệnh git rebase sẽ đưa toàn bộ nhánh fixbug làm base của master, do vậy phần base commit chũng của master và fixbug sẽ giữ lại sau đó tới commit của fixbug tại thời điểm tạo branh fixbug , sau đó cộng các commit tiếp theo của branch master => sẽ ghi lại lịch sử commit

![image](https://user-images.githubusercontent.com/43179688/187732698-c83cae71-d6d9-44a2-bae2-99fbd878c31c.png)
