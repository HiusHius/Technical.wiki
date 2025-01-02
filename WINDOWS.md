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
Mở thư mục Startup:
Nhấn Win + R, gõ shell:startup và nhấn Enter.
Thư mục Startup sẽ mở ra.
Thêm ứng dụng:
Tìm file chạy của ứng dụng (thường là .exe).
Copy shortcut của file đó (không copy file gốc).
Dán shortcut vào thư mục Startup.

