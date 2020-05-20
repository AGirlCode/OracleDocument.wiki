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
select to_char(1210.323, '9,999.00') from dual ;

select to_char (123456.123, '$9,999.00') from dual;

select to_char(sysdate, 'day, dd/MM/yyyy') from dual; --wednesday, 20/05/2020

select to_char(sysdate, 'dy, dd/MM/yyyy') from dual; -- wed, 20/05/2020

--
select extract (day from sysdate) from dual ;

--
select to_date(sysdate, 'dd/MM/yyyy') -1 from dual ;

select add_months(sysdate, 1) from dual ; -- cong thang

select months_between (sysdate, sysdate -1) from dual ;

-- 
select instr('abcdef', 'bc') from dual; -- Vi tri cua 'bc' trong chuoi: 2

select substr ('abcdef', 3,4) from dual; -- lay 4 ky tu ke tu vi tri thu 3

select ltrim ('aaaaabccdabcdef word', 'ab') from dual; -- Lay chuoi ke tu sau chuoi 'ab': ccdabcdef word

select round (1231231.42356, 2) from dual ; -- Ham lam tron den n chu so sau dau thap phan
```
