### 1. Cấu trúc Storeprocedure
```sql 
PROCEDURE spnoti_notisent_get (p_clientcode   IN     VARCHAR2,
                               p_out             OUT SYS_REFCURSOR)
AS
BEGIN
... 
END;
```
Sử dụng phân trang trong lấy dữ liệu
```sql
OPEN p_out FOR
        SELECT *
          FROM (SELECT datatable.*, ROWNUM AS rnum
                  FROM (SELECT aid,
                               aclientcode,
                               atype,
                               atitle,
                               acontent,
                               asubcontent,
                               aimage,
                               asilent,
                               aurl,
                               acreatedate,
                               ascheduledate,
                               atargetapp,
                               asource,
                               asentdate,
                               anotificationid,
                               astatuscode,
                               astatusdetail,
                               areadstatus,
                               adata
                          FROM tnoti_notisent noti
                         WHERE noti.aclientcode = UPPER (p_clientcode))
                       datatable)
         WHERE     rnum >= p_pageindex * p_pagesize + 1
               AND rnum <= (p_pageindex + 1) * p_pagesize;

    COMMIT;

```