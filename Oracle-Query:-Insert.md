### 1. Insert into Select

Sử dụng để insert dữ liệu vào 1 bảng dựa trên data 1 bảng khác
```sql
INSERT INTO target_table (col1, col2, col3)
SELECT col1,
       col2,
       col3
FROM source_table
WHERE condition;


PROCEDURE spnoti_notisending_info_get (p_out OUT SYS_REFCURSOR)
AS
/*
* Create by: HoaDT
* Create date: 06/04/2020
* Description: Lấy danh sách thông báo chưa gửi và DeviceID tương ứng với loại app Trade, FU
*/
BEGIN
    -- Chuyển các notification ở bảng TNOTI_NOTISENDING ko có deviceID tương ứng sang bảng TNOTI_NOTISENT
    INSERT INTO tnoti_notisent (aid,
                                aclientcode,
                                atype,
                                atitle,
                                acontent,
                                asubcontent,
                                atitle_en,
                                acontent_en,
                                asubcontent_en,
                                aimage,
                                asilent,
                                aurl,
                                acreatedate,
                                ascheduledate,
                                atargetapp,
                                asource,
                                adata)
        SELECT noti_sending.aid,
               noti_sending.aclientcode,
               noti_sending.atype,
               noti_sending.atitle,
               noti_sending.acontent,
               noti_sending.asubcontent,
               noti_sending.atitle_en,
               noti_sending.acontent_en,
               noti_sending.asubcontent_en,
               noti_sending.aimage,
               noti_sending.asilent,
               noti_sending.aurl,
               noti_sending.acreatedate,
               noti_sending.ascheduledate,
               noti_sending.atargetapp,
               noti_sending.asource,
               noti_sending.adata
          FROM tnoti_notisending noti_sending
               INNER JOIN tnoti_deviceuserinfo device
                   ON noti_sending.aclientcode = device.aclientcode
         WHERE     (   device.adeviceidezmobiletrading IS NULL
                    OR device.adeviceidezmobiletrading = '')
               AND (   device.adeviceidezmobilefutures IS NULL
                    OR device.adeviceidezmobilefutures = '')
               AND (   device.adeviceideztrade IS NULL
                    OR device.adeviceideztrade = '')
               AND (   device.adeviceidezfutures IS NULL
                    OR device.adeviceidezfutures = '');

    COMMIT;

    OPEN p_out FOR
        SELECT noti.aid,
               noti.aclientcode,
               noti.atype,
               noti.atitle_en,
               noti.acontent_en,
               noti.asubcontent_en,
               noti.atitle,
               noti.acontent,
               noti.asubcontent,
               noti.aimage,
               noti.asilent,
               noti.aurl,
               noti.acreatedate,
               noti.ascheduledate,
               noti.atargetapp,
               noti.asource,
               noti.adata,
               -- platform tương ứng: EzMobileTrading/EzMobileFutures
               CASE
                   WHEN noti.atargetapp = 'TRADE'
                   THEN
                       device.aplatformezmobiletrading
                   ELSE
                       device.aplatformezmobilefutures
               END
                   platform,
               -- appversion tương ứng EzMobileTrading/EzMobileFutures
               CASE
                   WHEN noti.atargetapp = 'TRADE'
                   THEN
                       device.aappversionezmobiletrading
                   ELSE
                       device.aappversionezmobilefutures
               END
                   appversion,
               --deviceid_app tương ứng EzMobileTrading/EzMobileFutures
               CASE
                   WHEN noti.atargetapp = 'TRADE'
                   THEN
                       device.adeviceidezmobiletrading
                   ELSE
                       device.adeviceidezmobilefutures
               END
                   deviceid_app,
               --deviceid_web tương ứng EzTrade/ EzFutures
               CASE
                   WHEN noti.atargetapp = 'TRADE'
                   THEN
                       device.adeviceideztrade
                   ELSE
                       device.adeviceidezfutures
               END
                   deviceid_web,
               device.adevicemodel
          FROM tnoti_notisending noti
               INNER JOIN tnoti_deviceuserinfo device
                   ON noti.aclientcode = device.aclientcode;

    COMMIT;
END;
```

