## Cài đặt

- Phần mềm cần thiết: SQL NAVIGATOR BẢN 6 VÀ BẢN 7.

  - B1: Giải nén 2 file database vào cùng 1 thư mục 
  Tìm và chạy file .exe với quyền admin
  db name là orcl. Mặc định username là system. Pass (do mình nhập): abcd12345678
  - B2: Giải nén và chạy client
  - B3: Chạy sql Navigator bản 6 => nhập site + pass
  - B4: Chạy sql navigator bản 7 => 
  - B5: Biến Oracle_home - biến TNSNAMES
  - B6: Restart lại máy.
  - B7: Chỉnh sửa nội dung trong file .oRA theo link tương tự như sau. Nếu chưa có file tnsnames.oRA thì vào mục. SAMPLE để copy file đó ra ngoài này.

- Xem chi tiết cách cấu hình hơn [tại đây](https://docs.google.com/document/d/1NiSnsrnKniYwjCBrbFuAH70_gjACzvHL-58a6eiE4cI/edit). 

## Gỡ cài đặt

- Đầu tiên, ấn Start -> Run -> Services.msc, tìm kiếm tất cả các file bắt đầu bằng Ora* và dừng chúng.  

- Tiếp đến, Gỡ cài đặt thủ công và xoá sạch Oracle cho Windows bằng cách sau: 

  - 1. Gỡ cài đặt tất cả Oracle bằng Oracle Universal Installer (OUI).  
  - 2. Xóa khóa HKEY_LOCAL_MACHINE/SOFWARE/ORACLE (và HKEY_LOCAL_MACHINE \ SOFTWARE \ Wow6432Node \ ORACLE trên 64 bit) có chứa các mục đăng ký cho tất cả các sản phẩm của Oracle bằng cách sử dụng regedit.  
  - 3. Xóa mọi tham chiếu đến Oracle Service / thành phần của Oracle trong vị trí đăng ký sau: 
HKEY_LOCAL_MACHINE / SYSTEM / CurrentControlSet / Services /.  Tìm kiếm các mục chính bắt đầu bằng "Ora" rõ ràng có liên quan đến Oracle.  
  - 4. Khởi động lại máy.  
  - 5. Xóa thư mục ORACLE_BASE.  (i.e C:\ Oracle)
  - 6. Xóa thư mục C: \ Program Files \ Oracle 
  - 7. Làm trống thư mục tạm thời.  
  - 8. Làm trống thùng rác.
