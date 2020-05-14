## Create table

- Đổi tên bảng: 
```sql
rename employee to emp
```

```sql

```

```sql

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
Link tham khảo: 

1. [User-Defined Datatypes Object Type Part-1 | by Mr.Vaman Deshmukh](https://www.youtube.com/watch?v=raFeO58E9eg)
2. [User-Defined Types in PL/SQLCollections: Nested Table | Mr.Vaman Deshmukh](https://www.youtube.com/watch?v=H5u1Kk5-QWI)
3. [Collections in Oracle Associative Array | by Mr.Vaman Deshmukh](https://www.youtube.com/watch?v=qIohvW82WN8)
