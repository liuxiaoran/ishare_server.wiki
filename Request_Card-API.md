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
"id": "",
"shop_name": "东方名剪(知春路店)",
"shop_location": "知春路17-11",
"shop_longitude": "116.349234",
"shop_latitude": "39.9832343",
"publish_time": "2015-06-03 14:31:37",
"discount": "6.5",
"ware_type": "1",
"trade_type": "1",
"description": "",
"user_location": null,
"nickname": "杨俊林",
"avatar": "http:\/\/wx.qlogo.cn\/mmopen\/nua0lvd6eyoYGRUZWdomqvVFGT7Td3egD8HH4SlFiab7EJyYm9Om4h2163UicVdrEcwItHuc7yXPsDWWhN6fGZ5D3vQ3vaIjrU\/0",
"gender": "男",
"owner_distance": 1.7,
"shop_distance": 1.7,
        }
    ]
}
```


#### 用户更新借卡请求(可以只传递需要更新的字段) card/Request_Card_C/update POST

参数名称|备注
---|---
id|借卡请求的id
shop_name|商店名称
shop_location|商店位置
shop_longitude|商店经度
shop_latitude|商店纬度
user_location|用户求卡位置
user_longitude|用户位置经度
user_latitude|用户位置纬度
discount|折扣
ware_type|请求卡的类型
description|请求描述

```json
{
    "status": 0,
    "message": "success"
}
```

#### 删除用户借卡请求   card/Request_Card_C/delete POST

参数名称|备注
---|---
id|借卡请求的id

```json
{
    "status": 0,
    "message": "success"
}
```