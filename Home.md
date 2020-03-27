# 1. Các câu lệnh chung
## 1.1 Database

- Check version Oracle: 
```sql 
SELECT * FROM PRODUCT_COMPONENT_VERSION; 
```

- Lấy toàn bộ column_name: 
```sql
SELECT  column_name FROM USER_TAB_COLUMNS
WHERE table_name = 'TNOTI_NOTISENDING'
```

## 1.2. Column 
- Thay đổi DataType:
ALTER TABLE customers MODIFY customer_name varchar2(100) NOT NULL;

- Xóa cột:
ALTER TABLE table_name DROP COLUMN column_name;