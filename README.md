https://youtu.be/6erjbuk3iCg

LAB 6 - An toàn mạng và giám sát hệ thống

Bài thực hành gồm tạo máy chủ web, đối chiếu IP và MAC của gateway, quan sát TCP và ICMP, kiểm tra cổng và giám sát CPU, RAM.

Cài Python 3.12 trên Windows. Cài thêm Npcap cho các bài bắt gói tin.
Mở thư mục Lab06 chứa requirements.txt trong VS Code và chạy lần lượt các lệnh sau trong PowerShell.

py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe .\kiem_tra_moi_truong.py

Chạy thử máy chủ web bằng lệnh sau.

.\.venv\Scripts\python.exe .\webserver\webserver-html.py

Mở http://127.0.0.1:8080 trên trình duyệt. Nhấn Ctrl+C trong PowerShell để dừng máy chủ.
