## Tổng hợp các hàm T-sql trong truy vấn dữ liệu cần dùng
- Max/min/avg/sum: lấy GTLN/ GTNN/ Trung bình/ tổng của 1 cột của bảng: 
```sql
select max(column_name) from table_name;
```
- Count: đếm các bản ghi được select trong chuỗi truy vấn ra. Thường sẽ Count(cột primary key) hoặc ưu tiên để count(1).

Hạn chế dùng count(*).
```sql
select count(1) from table_name.
```
- Square: tính bình phương
```sql
select round(12.55555, 3) from dual  
```
- Chuyển cột ```sql acontent_en``` sang kiểu dữ liệu ```SQL CLOB```
```sql
alter table tnoti_notisent add (tempdetails varchar2(4000));

UPDATE tnoti_notisending
   SET tempdetails = acontent_en;

UPDATE tnoti_notisending
   SET acontent_en = NULL;                                                   

ALTER TABLE tnoti_notisending
    MODIFY acontent_en LONG;                                                       

ALTER TABLE tnoti_notisending
    MODIFY acontent_en CLOB;

UPDATE tnoti_notisending
   SET acontent_en = tempdetails;

ALTER TABLE tnoti_notisending
    DROP COLUMN tempdetails;
```
```sql

```
```sql

```
```sql

```
```sql

```
```sql

```
```sql

```