# ƯU TIÊN KẾT NỐI MẠNG TRONG LINUX/UBUNTU

Sử dụng toolifmetric:
- Chạy lệnh sudo apt install ifmetric => route -n
Hiện bảng hệ thống mạng trên máy.
![image](https://github.com/HiusHius/Technical/assets/139254284/a71cc425-ceba-4223-97cc-7566ece0a6d9)

Ở đây, eth0 có số liệu thấp hơn nên nó sẽ được ưu tiên hơn wlan0. Nếu bạn muốn thích wlan0 hơn, hãy hạ số liệu của nó xuống:
lệnh sudo ifmetric wlan0 50
![image](https://github.com/HiusHius/Technical/assets/139254284/11b37e45-80ab-42a5-a65a-b04c479c59b7)


