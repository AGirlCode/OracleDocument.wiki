## Cú pháp chung
```sql
ALTER TABLE table_name
ADD/MODIFY/DROP
options [ENABLE/DISABLE clause] 
```
**Chú ý**: 
- Khi dùng MODIFY ko thể chuyển tính chất của 1 column NULL thành NOT NULL 
- Ko thể dùng MODIFY để định nghĩa các CONSTRAINT trừ ràng buộc NULL/NOT NULL. Muốn sửa CONSTRAINT cần xoá chúng sau đó add thêm vào.
- Ko thể thêm 1 cột NOT NULL nếu bảng đã có dữ liệu. Phải thêm cột NULL vào => điền đầy đủ số liệu => Chuyển thành NOT NULL.
- Ko thể chuyển đổi kiểu dữ liệu nếu cột đã có data

## CREATE table


## INSERT table

## ALTER table 
- Đổi tên bảng: ```sql rename table_name_old TO table_name_new ```

## DELETE table
- Drop Table: 
```sql
-- Xoá tất cả dữ liệu
-- View và sysnonym liên quan vẫn còn nhưng ko có giá trị
-- Các giao dịch chưa giải quyết xong sẽ dc commit
-- Chỉ người tạo bảng hoặc DBA mới có thể xoá TABLE.

DROP TABLE table_name
```
- Xoá dữ liệu của bảng: 
```sql 
    TRUNCATE table table_name 
    execute immediate 'truncate  table noti.tmp_tnoti_notisent';
```
## Comment table: 
```sql
Comment on table table_name IS 'Thông tin bảng';
Comment on column table_name.column_name IS 'Thông tin column';
``` 


## Create DataType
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

```
## Create Nested Table


## Sequence
```sql
CREATE SEQUENCE schema_name.sequence_name
[INCREMENT BY interval]
[START WITH first_number]
[MAXVALUE max_value | NOMAXVALUE]
[MINVALUE min_value | NOMINVALUE]
[CYCLE | NOCYCLE]
[CACHE cache_size | NOCACHE]
[ORDER | NOORDER];
```
Ví dụ
```sql
CREATE SEQUENCE id_seq
    INCREMENT BY 10
    START WITH 10
    MINVALUE 10
    MAXVALUE 100
    CYCLE
    CACHE 2;
```
## INDEX
```SQL
-- Tạo index
CREATE INDEX index_name 
ON table_name(column1[,column2,...])
-- Chuyển tablespace cho index
ALTER INDEX tnoti_SETTING_PK REBUILD TABLESPACE idxtbs;
```
Link tham khảo: 

1. [User-Defined Datatypes Object Type Part-1 | by Mr.Vaman Deshmukh](https://www.youtube.com/watch?v=raFeO58E9eg)
2. [User-Defined Types in PL/SQLCollections: Nested Table | Mr.Vaman Deshmukh](https://www.youtube.com/watch?v=H5u1Kk5-QWI)
3. [Collections in Oracle Associative Array | by Mr.Vaman Deshmukh](https://www.youtube.com/watch?v=qIohvW82WN8)
