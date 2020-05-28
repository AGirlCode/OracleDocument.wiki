## Function
Hàm là 1 nhóm các câu lệnh PL/SQL thực hiện chức năng nào đó, **Không làm thay đổi CSDL**. Hàm sẽ trả về giá trị ngay tại lời gọi của nó.
```sql
create or replace function func_name(input1 IN type, input2 IN type)
return type
is|as
begin
-- content
return type_value;
end;
```

- Huỷ function: ```sql DROP function func_name```

- Gọi hàm: 
```sql
-- Khi gọi hàm phải khai báo 1 biến trả về
c integer;
c := func_sum(1,2);
```
## StoreProcedure
Là 1 nhóm các lệnh thực hiện chức năng nào đó có thể được gom lại trong 1 thủ tục nhằm làm tăng khả năng xử lý, khả năng sử dụng chung, tăng tính bảo mật và an toàn dữ liệu, tiện ích trong phát triển.

SP có thể làm thay đổi dữ liệu của DB thông qua các hàm INSERT, UPDATE, DELETE, DROP...

**Thủ tục** ko trả về giá trị trực tiếp như hàm (**Function**)
```sql 
-- IN/OUT là loại tham số, mặc định ko ghi gì là IN. 
-- IN OUT là tham số kết hợp cả input và output
-- Các datatype ko có LENGTH
PROCEDURE spnoti_notisent_get (p_clientcode   IN     VARCHAR2,
                               p_returncode   OUT    NUMBER,
                               p_out             OUT SYS_REFCURSOR)
IS|AS
-- Phần khai báo biến nội bộ của hàm, bắt buộc phải có length
v_sum number(2);
BEGIN
-- content

-- Với sp có out thì bắt buộc phải gán giá trị cho nó
p_out := null;
END;
```

Xoá 1 store procedure
```sql 
drop procedure sp_name
```

Đổi tên 1 sp
```sql

```

### Một số ví dụ thường gặp
```sql
-- Sử dụng phân trang trong lấy dữ liệu
OPEN p_out FOR
        SELECT *
          FROM (SELECT datatable.*, ROWNUM AS rnum
                  FROM (SELECT aid,
                               aclientcode,
                               atype,
                               atitle,
                               acontent,
                               asubcontent
                          FROM tnoti_notisent noti
                         WHERE noti.aclientcode = UPPER (p_clientcode)) datatable)
         WHERE     rnum >= p_pageindex * p_pagesize + 1
               AND rnum <= (p_pageindex + 1) * p_pagesize;

    COMMIT;

```