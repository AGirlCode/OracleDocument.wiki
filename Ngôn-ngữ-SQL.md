## Create table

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