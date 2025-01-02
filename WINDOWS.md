# **CÁCH CHỈNH FULL MÀN HÌNH WINDOW**

- Cách 1: Chỉnh full màn hình bằng Intel Graphics Cách này có thể sử dụng trên cả máy tính cây hoặc laptop (máy tính xách tay), trên hệ điều hành Windows 7, 8 hoặc 10. Tất nhiên là với điều kiện máy tính của bạn phải sử dụng card màn hình Intel.

Các bước thao tác:

Bước 1: Click chuột phải vào vị trí bất kì trên desktop → Chọn Intel Graphics Settings

Bước 2: Chọn Display

Bước 3: Chọn General Settings (cột bên trái) → Chọn Scale Full Screen

Bước 4: Nhấn chọn Apply (góc trái bên dưới màn hình) để hoàn tất việc thiết lập chế độ full màn hình

Lưu ý:Ở Bước 1, nếu bạn không thấy tùy chọn Intel Graphics Settings nghĩa là:

Máy tính chưa cập nhật driver

Không được trang bị card màn hình IntelLưu ý:Ở Bước 1, nếu bạn không thấy tùy chọn Intel Graphics Settings nghĩa là:

Máy tính chưa cập nhật driver

Không được trang bị card màn hình Intel

- Cách 2: chỉnh full màn hình laptop bằng Regedit

Bước 1: Mở hộp thoại Run bằng cách sử dụng tổ hợp phím tắt "Windows + R" → Gõ "regedit" vào khung tìm kiếm → Chọn OK - Bước 2: Trong Registry Editor, bạn nhấn chọn theo đường dẫn sau: Computer > HKEY_LOCAL_MACHINE > SYSTEM > ControlSet001 > Control > GraphicsDrivers > Configuration - Bước 3: Click vào từng nhánh con của thư mục Configuration → Mở thư mục 00 của từng nhánh Lưu ý: Các bước còn lại cũng làm tương tự cho từng nhánh con - Bước 4: Nhấp chuột phải vào Scaling (danh sách bên trái) → Chọn Modify…​- Bước 5: Tại mục Value data chỉnh thông số về 3 → Nhấn OK để hoàn tất quá trình cài đặt

Bước 6: Tiếp tục lặp lại tương tự với các nhánh còn lại (danh sách nhánh được hiển thị ở Bước 3)

Bước 7: Reset lại máy và mở ứng dụng, chúng đã có thể hiển thị full màn hình như bạn mong muốn


# SỬA LỖI KHÔNG UPDATE ĐƯỢC TRÊN WIN 7
- Ở trên win 7 thường chúng ta hay gặp lỗi KB3138612 không update được win dẫn tới một số lỗi không Activation key win  7 được, để khắc phục lỗi này chúng ta cần cài bản vã lỗi win 7 [Download](https://www.catalog.update.microsoft.com/Search.aspx?q=KB3138612)
# Windows 10 Activation Error 0xc0ea000a
* Mở powershell với quyền administrator
* Nhập lệnh sau: slmgr -ipk key win
* cuối cùng nhập lệnh: lmgr -ato
# AUTO RUN ỨNG DỤNG KHI MỞ MÁY
## Cách 1: Thêm vào thư mục Startup
Mở thư mục Startup:
Nhấn Win + R, gõ shell:startup và nhấn Enter.
Thư mục Startup sẽ mở ra.
Thêm ứng dụng:
Tìm file chạy của ứng dụng (thường là .exe).
Copy shortcut của file đó (không copy file gốc).
Dán shortcut vào thư mục Startup.
## Cách 2: Sử dụng Task Scheduler
Mở Task Scheduler:
Nhấn Win + S, gõ Task Scheduler và mở ứng dụng.
Tạo Task mới:
Trong thanh bên phải, chọn Create Task.
Cài đặt Task:
General:
Đặt tên cho Task (VD: Auto Run App).
Chọn Run whether user is logged on or not.
Triggers:
Nhấn New, chọn At startup.
Actions:
Nhấn New, chọn Start a program.
Chọn đường dẫn đến file chạy của ứng dụng (.exe).
Lưu Task:
Nhấn OK, nhập mật khẩu (nếu cần).
## Cách 3: Sử dụng Registry Editor
Lưu ý: Phương pháp này yêu cầu cẩn thận vì chỉnh sửa Registry có thể ảnh hưởng đến hệ thống.

Mở Registry Editor:
Nhấn Win + R, gõ regedit và nhấn Enter.
Đi tới khóa khởi động:
Điều hướng đến:
mathematica
Sao chép mã
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run
Thêm mục khởi động:
Nhấp chuột phải vào khoảng trống, chọn New > String Value.
Đặt tên cho mục (VD: MyApp).
Nhấp đúp vào mục vừa tạo, nhập đường dẫn đầy đủ đến file chạy của ứng dụng.
## Cách 4: Sử dụng tùy chọn trong ứng dụng
Một số ứng dụng có tùy chọn tự động khởi động khi mở máy.
Kiểm tra trong phần Settings hoặc Preferences của ứng dụng và bật tùy chọn như "Run on startup" hoặc "Launch at boot".
Kiểm tra lại
Khởi động lại máy tính để kiểm tra xem ứng dụng có tự động chạy hay không.
Nếu không, hãy kiểm tra lại trong Task Manager:
Nhấn Ctrl + Shift + Esc, chuyển sang tab Startup.
Đảm bảo ứng dụng của bạn được bật (Enabled).
