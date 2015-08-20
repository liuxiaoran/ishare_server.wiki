#### 用户发布求卡请求 request/Add_Request_Card_C POST

参数名称|备注
---|---
open_id|用户openid
shop_name|商店名称
shop_location|商店位置
shop_longitude|商店经度
shop_latitude|商店纬度
discount|折扣
ware_type|卡的类型
trade_type|行业类型
description|请求描述
user_longitude|发请求时的经度
user_latitude|发请求时的纬度

```json
{
    "status": 0,
    "message": "success"
}
```


#### 用户获取附近的借卡请求 request/Get_Request_Card_C POST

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
"id": 1,
"owner_id": "oyIsQt3cJEVQEK4-dFdD1M__tPQk",
"shop_name": "东方名剪(知春路店)",
"shop_location": "知春路17-11",
"shop_longitude": 116.349234,
"shop_latitude": 39.9832343,
"publish_time": "2015-06-03 14:31:37",
"discount": 6.5,
"ware_type": 1,
"trade_type": 1,
"description": "求一张理发卡",
"user_longitude": 116.348897,
"user_latitude": 39.983271,
"nickname": "杨俊林",
"avatar": "http:\/\/wx.qlogo.cn\/mmopen\/nua0lvd6eyoYGRUZWdomqvVFGT7Td3egD8HH4SlFiab7EJyYm9Om4h2163UicVdrEcwItHuc7yXPsDWWhN6fGZ5D3vQ3vaIjrU\/0",
"requester_gender": "男",
"distance": 0.00000011491589000140612,
"shop_distance": 1.7,
        }
    ]
}
```


#### 用户获取自己发布的请求 request/Get_My_Request_C POST

参数名称|备注
---|---
page_num|页码
page_size|每页大小

```json
{
    "status": 0,
    "message": "success",
    "data": 
    [
        {
"id": 1,
"shop_name": "东方名剪(知春路店)",
"shop_location": "知春路17-11",
"shop_longitude": 116.349234,
"shop_latitude": 39.9832343,
"publish_time": "2015-06-03 14:31:37",
"discount": 6.5,
"ware_type": 1,
"trade_type": 1,
"description": "求一张理发卡",
"longitude": 116.348897,
"latitude": 39.983271,
"location": "海淀区知春路29号7-1号",
"nickname": "杨俊林",
"avatar": "http:\/\/wx.qlogo.cn\/mmopen\/nua0lvd6eyoYGRUZWdomqvVFGT7Td3egD8HH4SlFiab7EJyYm9Om4h2163UicVdrEcwItHuc7yXPsDWWhN6fGZ5D3vQ3vaIjrU\/0",
"gender": "男",
"distance": 0.00000011491589000140612,
"shop_distance": 1.7,
        }
    ]
}

```
#### 用户更新借卡请求(可以只传递需要更新的字段) request/Update_Request_Card_C POST

参数名称|备注
---|---
id|借卡请求的id
shop_name|商店名称
shop_location|商店位置
shop_longitude|商店经度
shop_latitude|商店纬度
discount|折扣
ware_type|请求卡的类型
trade_type|请求卡的行业类型
description|请求描述
user_longitude|用户位置经度
user_latitude|用户位置纬度

```json
{
    "status": 0,
    "message": "success"
}
```

#### 删除用户借卡请求   request/Delete_Request_Card_C POST

参数名称|备注
---|---
id|借卡请求的id

```json
{
    "status": 0,
    "message": "success"
}
```

#### 得到请求详情 request/Get_Request_Card_C `GET`
参数名称|备注
---|---
id请求id

响应
```json
{
   "status": 0,
    "message": "success",
    "data": 
    
        {
"id": 1,
"owner_id": "oyIsQt3cJEVQEK4-dFdD1M__tPQk",
"shop_name": "东方名剪(知春路店)",
"shop_location": "知春路17-11",
"shop_longitude": 116.349234,
"shop_latitude": 39.9832343,
"publish_time": "2015-06-03 14:31:37",
"discount": 6.5,
"ware_type": 1,
"trade_type": 1,
"description": "求一张理发卡",
"user_longitude": 116.348897,
"user_latitude": 39.983271,
"nickname": "杨俊林",
"avatar": "http:\/\/wx.qlogo.cn\/mmopen\/nua0lvd6eyoYGRUZWdomqvVFGT7Td3egD8HH4SlFiab7EJyYm9Om4h2163UicVdrEcwItHuc7yXPsDWWhN6fGZ5D3vQ3vaIjrU\/0",
"requester_gender": "男",
"distance": 0.00000011491589000140612,
"shop_distance": 1.7,
        }
    
}
}
```