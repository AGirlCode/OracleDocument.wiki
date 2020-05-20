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
Là con trỏ được đặt tên bởi người sử dụng. 

```sql 
-- trong đó SELECT phải chỉ ra cụ thể là lấy column nào
-- phần khai báo này phải được đặt trong vùng khai báo biến (Trước Begin của khối)
-- Trong ngôn ngữ thủ tục PL/SQL, để xử lý dữ liệu lưu trong csdl, đầu tiên dữ liệu cần dc ghi vào các biến. 
-- Giá trị trong biến có thể được thao tác. Dữ liệu của các bảng ko thể tham khảo trực tiếp
CURSOR name_cursor is select ... from... 

```
- Các bước khai báo và sử dụng
```sql
-- Mở con trỏ
OPEN cursor_name;

-- Gọi 1 dòng trong tập dữ liệu của con trỏ. Hoặc lặp để gọi tất cả các dòng của con trỏ
FETCH cursor_name INTO biến1, biến2, ... biến n;

-- Đóng con trỏ, giải phóng khỏi bộ nhớ
CLOSE cursor_name;
```
- 4 thuộc tính cơ bản ```sql %NOTFOUND, %FOUND, %ROWCOUNT, %ISOPEN ```
  * ```sql %NOTFOUND (ngược lại %NOTFOUND)```: mang giá trị TRUE khi đã fetch đến dòng cuối cùng của con trỏ. Và bằng FALSE khi lệnh FETCH trả về ít nhất 1 dòng hoặc chưa FETCH đến dòng cuối cùng.
```sql
OPEN cur_first;
LOOP 
    FETCH cur_first INTO v_emp, v_sal;
    EXIT WHEN cur_first%NOTFOUND;
END LOOP;
```
   * ```sql %FOUND```: ngược lại của NOTFOUND
   * ```sql %ROWCOUNT```: đi kèm lệnh FETCH
```sql
    IF cur_first%ROWCOUNT = 1000 then exit;
    END IF;
```
   * ```sql %ISOPEN ```: 

- Duyệt con trỏ tường minh dùng ```sql FOR... LOOP```
```sql
FOR ten_bien in cur_first LOOP
-- các câu lệnh

END LOOP;
```


