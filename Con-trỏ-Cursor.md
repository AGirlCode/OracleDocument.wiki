Cursor là kiểu biến có cấu trúc, cho phép ta xử lý dữ liệu gồm nhiều dòng. Thao tác với Cursor qua từng dòng dữ liệu. Dòng dữ liệu được định vị bởi 1 con trỏ. Với việc dịch chuyển con trỏ, ta có thể lấy được toàn bộ dữ liệu của 1 dòng hiện tại.

## Con trỏ tiềm ẩn
Mệnh đề SQL được xử lý bởi Oracle và ko được đặt tên bởi người sử dụng. Các lệnh sql được thực hiện trong 1 con trỏ tiềm ẩn bao gồm SELECT .. INTO, UPDATE, INSERT, DELETE.

Trước khi thi hành các câu SQL thì các con trỏ tiềm ẩn ở trạng thái NULL.

- ```sql SQL%NOTFOUND ```: trả về TRUE nếu câu lệnh sql ko tìm thấy dữ liệu
- ```sql SQL%FOUND```: trả về TRUE nếu câu sql tìm thấy dữ liệu.
- ```sql SQL%ROWCOUNT ```: trả về số dòng dữ liệu mà câu lệnh SQL tìm thấy.
- ```sql SQL%ISOPEN```: trả về TRUE nếu con trỏ đang ở trạng thái mở.

```sql
-- ví dụ: 
begin 
    select * from tnoti_notisending where aclientcode = '058C031289';
    if sql%notfound then 
        dbms_output.put_line('not found');  
    elsif sql%found then
        delete tnoti_notisending where aclientcode = '058C031289';
    end if;
end;
```
## Con trỏ tường minh