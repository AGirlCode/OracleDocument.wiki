# 1. Tạo schema

 - B1: create user schema_name identified by schema_password;
 - B2: grant create session to schema_name; 
 - B3:  Cấp vùng nhớ cho Schema: 
```sql
ALTER USER PHUCVMTEST quota 100M on users;
```

 - Gán role: 

```sql
GRANT UNLIMITED TABLESPACE TO trading;

GRANT CONNECT, RESOURCE, DBA TO trading;

```
 - B4: Gán quyền cho user
```sql
grant create procedure to noti with admin option;

grant create any procedure to noti with admin option;

grant alter any procedure to noti with admin option;

grant drop any procedure to noti with admin option;

grant execute any procedure to noti with admin option ;

grant grant any object privileges to noti;
 
grant grant any privileges to noti;

grant create any table to noti with admin option;

grant alter any table to noti with admin option;

grant drop any table to noti with admin option;

grant select any table to noti with admin option;

grant update any table to noti with admin option;

grant insert any table to noti with admin option;

grant delete any table to noti with admin option;

grant grant any object privileges to noti with admin option;

grant grant any object privileges to phucvmtest with admin option;

grant create tablespace to phucvmtest with admin option;

grant alter tablespace to phucvmtest with admin option;

grant drop tablespace to phucvmtest with admin option;

grant create tablespace to phucvmtest with admin option;

```
- B5: kiểm tra schema có những quyền nào
```sql
 select * from session_privs;
```

- B6: Gán quyền thực thi sp cho schema khác
```sql
grant execute on  spnoti_notisending_insert to rpt ;

grant select on tnoti_notisending to rpt;
```