# 1. Check version Oracle: 
SELECT * FROM PRODUCT_COMPONENT_VERSION;

# 2. Bảng
 - Lấy tất cả tên cột của 1 bảng:
 
```oracle 
SELECT column_name FROM USER_TAB_COLUMNS WHERE table_name = 'TNOTI_NOTISENDING'
```