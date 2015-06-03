#### 用户发布求卡请求 card/Request_Card_C POST

参数名称|备注
---|---
shop_name|商店名称
shop_location|商店位置
shop_longitude|商店经度
shop_latitude|商店纬度
user_location|用户求卡位置
user_longitude|用户位置经度
user_latitude|用户位置纬度
open_id|请求借卡用户的open_id
discount|折扣
ware_type|请求卡的类型
description|请求描述

```json
{
    "status": 0,
    "message": "success"
}
```


#### 用户获取附近的借卡请求 card/Request_Card_C/get POST

参数名称|备注
---|---
user_longitude|用户位置经度
user_latitude|用户位置纬度
page_num|页码
page_size|每页大小

```json
{
    "status": 0,
    "message": "success",
    "data": 
    [
        {
        }
    ]
}
```