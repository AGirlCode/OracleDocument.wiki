## Các kiểu dữ liệu cơ bản

- **Char**: Để khai báo 1 chuỗi có chiều dài cố định. Các mục tên ngắn hơn sẽ dc tự động thêm các khoảng trống vào cho đủ chiều dài. Và ko cho phép gán các giá trị dài hơn chiều dài chỉ định.

Chiều dài tối đa cho phép là 255.

- **Varchar2**: dùng để khai báo chuỗi ký tự có chiều dài thay đổi. Và ko cho phép gán các giá trị dài hơn chiều dài chỉ định.

Chiều dài tối đa là 2000 byte.

- **Number**: kiểu số âm, dương, số với dấu chấm động.

Ví dụ: 
```sql 
Number(1): số chỉ có 1 chữ số
Number(4, 2): số có 4 chữ số, trong đó 2 chữ số phần thập phân 
Number (7, -2): 1234567.89 => 1234500
Number (-7, 2): Ko hợp lệ
```
- **Date**: chứa dữ liệu ngày và thời gian. Mặc dù kiểu ngày và thời gian có thể chứa trong kiểu **char** và **number**

  * Kiểu **Date** lưu được Thế kỷ, năm, tháng, ngày, giờ, phút và giây.
  * Ko gán được kiểu date trực tiếp, mà phải thông qua hàm **TO_DATE**
  * Gán 1 gía trị kiểu ngày mà ko chỉ thời gian => mặc định là 12h đêm
  * Gán giá trị kiểu ngày mà ko chỉ ra ngày => mặc định là ngày đầu tiên của tháng
  * **Sysdate** là ngày và thời gian hệ thống
```sql
SYSDATE + 1 = ngày hôm sau
SYSDATE -7 = cách đây 1 tuần
SYSDATE + (10/1440) = mười phút sau
```

## Oracle User Defined DataType
### Create DataType
```sql
--
describe tnoti_notisent
-- B1: create type:
create type address as object (hno varchar2(20), street varchar2(20),   city varchar2(20));
-- B2: create table
CREATE TABLE userinfo( userName varchar2(50), location address)
-- B3: insert du lieu vao bang
insert into userinfo(userName, location)
values ('HOADT', address('52', 'LLQ', 'HA NOI'))
-- B4: Lay du lieu ra
SELECT u.USERNAME, u.LOCATION.HNO, u.LOCATION.STREET, u.LOCATION.CITY FROM userinfo U

-- Tạo type table 
CREATE OR REPLACE TYPE type_tnoti_number_array IS TABLE OF NUMBER;
```
### Create Nested Table


Link tham khảo: 

1. [User-Defined Datatypes Object Type Part-1 | by Mr.Vaman Deshmukh](https://www.youtube.com/watch?v=raFeO58E9eg)
2. [User-Defined Types in PL/SQLCollections: Nested Table | Mr.Vaman Deshmukh](https://www.youtube.com/watch?v=H5u1Kk5-QWI)
3. [Collections in Oracle Associative Array | by Mr.Vaman Deshmukh](https://www.youtube.com/watch?v=qIohvW82WN8)