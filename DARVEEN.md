# **RTC I101**
## INSTALL OS WIN 10 PRO
+ Chuẩn bị USB (Win PE)
+ File download: [Tại đây>>](https://1drv.ms/f/s!Ao1SiVb1J2y4goZxFtez330f6uGYyQ?e=OMsseh)

-Khởi động vào WIN PE

B1: Mở MiniTool fomat ổ chứa win cũ và tiến hành cấu hình ổ như sau
- UEFI(FAT 32) 100 MB EFI system partition
- MRP (NTFS) 100 MB Microsoft Reserved Partition
- RECOVERY (NTFS) 500 MB Recovery Environment 
- Data (NTFS) full 
=> Apply

B2: Mở Windows setup
- ở mục select location of windows installtion files chọn file .wim
- ở mục select location of the boot drive chọn phân vùng UEFI trên tablet
- Ở mục select location of the installtion drive chọn vùng data lưu trữ Win
- Chọn setup và chờ máy cài xong.
## RTC Upgrades the EC Program
1. Format USB với chuẩn Fat32 format
![image](https://github.com/HiusHius/Technical/assets/139254284/ab07b1b6-7cd1-4cd6-ad82-daf5cff9e083)

Nếu không format được theo chuẩn Fat32, bạn hãy sử dụng tool để cài.
![image](https://github.com/HiusHius/Technical/assets/139254284/fa5b5887-77cd-4e16-a288-78caae162a7c)
2. Copy file EC vào USB vừa setup và để ở mục ngoài USB không thuộc thư mục nào.
[Link download](https://1drv.ms/u/s!Ao1SiVb1J2y4iaQAvQuuG6shVveRGw?e=Up6cph)
![image](https://github.com/HiusHius/Technical/assets/139254284/2a829a1d-1746-408f-b96a-202066b0af73)
3. Dùng bộ mở rộng USB gắn bàn phím và USB flash rồi kết nối với tablet.
![image](https://github.com/HiusHius/Technical/assets/139254284/c7d9652f-4f65-4432-bb6a-cba2b5288c95)
4. Khởi động tablet nhấn F7 liên tục khi khởi động máy để vào chế đôn boot mode chọn chuẩn UEFI: USB nhấn Enter để tiến hành flash.

![image](https://github.com/HiusHius/Technical/assets/139254284/badec8ac-d266-4867-9461-6f77349b3490)

5.Chờ máy flash luôn để máy có dung lượng pin lớn hơn 10% máy sẽ tự khởi động lại khi hoàn tất flash.

![image](https://github.com/HiusHius/Technical/assets/139254284/21723cee-406e-4f5f-835d-540da7367ff9)



# DPC-9100
##  AUTORUN KHI CÓ NGUỒN CẤP
Vào BIOS => advanced => Miscellaneous configuration => Restore AC power loss => power on => F10 để save.

# VT-760A
## INSTALL OS ANDROID

