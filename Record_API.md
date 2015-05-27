### card/Add_Record_C(添加借卡记录) `POST`
参数|定义
---|---
borrow_id|借主
borrow_name|借主的nickname
lend_id|卡主
lend_name|卡主的nickname
card_id|要借的卡的id

返回结果
```json
{
   "status":1,
   "message":""
}
```

### card/Update_Record_C `POST`
参数|定义
---|---
id|借卡记录的id
status|要修改记录的状态(3=取消申请，2=申请借卡,1=归还,-1=借出，-2=同意借卡，-3=拒绝借卡)

返回结果
```json
{
   "status":1,
   "message":""
}
```

### card/query_Record_C `POST`
参数|定义
---|---
borrow_id|借卡人的id
lend_id|出借卡人的id
type|3=取消申请，2=申请借卡,1=归还,-1=借出，-2=同意借卡，-3=拒绝借卡
返回结果
```json
{
   "status":1,
   "message":"",
   "data":[
                     {
                        "id":1,
                        "borrow_id":"1245e356",
                        "borrow_name":"**",
                        "lend_id":"**",
                        "lend_name":"**",
                        "card_id":122,
                        "status":1,
                        "cancel_time":"2012-2-12 06:21:12",
                        "apply_time":"2012-2-12 06:21:12",
                        "return_time":"2012-2-12 06:21:12",
                        "lend_time":"2012-2-12 06:21:12",
                        "agree_time":"2012-2-12 06:21:12",
                        "reject_time":"2012-2-12 06:21:12",
                        "shop_name":"**",
                        "ware_type":1,
                        "discount":0.8,
                        "trade_type":2,
                        "shop_location":"***",
                        "shop_longitude":120.12,
                        "shop_latitude":123.12,
                        "img":"**",
                        "share_type":1
                     },

                  ]
}
```

### record/Record_C/add (添加借卡记录)
参数|定义
---|---
borrow_id|借主的id
lend_id|卡主的id
card_id|卡的id

```json
{
    "status": 0,
    "message": "success",
}
```

### record/Record_C/update(更新借卡记录)
参数|定义
---|---
id|借卡记录的id
status|借卡记录的状态 (1=申请借卡, 2=取消申请, 3=未归还(确认拿卡), 4=借卡人还卡, 5=借卡人还款,-1=同意借卡, -2=拒绝借卡, -3=卡主借出卡, -4=未付款(确认还卡), -5=卡主确认收款, 0=意外结束交易)

```json
{
    "status": 0,
    "message": "success",
}
```

### record/Record_C/get(获取借卡记录)
参数|定义
---|---
borrow_id|借主的id
lend_id|卡主的id (borrow_id 和 lend_id 二选一)
longitude|用户的经度
latitude|用户的纬度
type|借卡记录的类型 (暂时未区分，返回所有类型的借卡记录)

```json
{
"status": 0,
"message": "success",
"data": [
{
"id": "2",
"shop_name": "元泽美发",
"discount": "0.9",
"trade_type": "1",
"status": "1",
"borrow_id": "18811791727",
"lend_id": "18811791727",
"avatar": "avatar_test",
"shop_distance": 0.308371296578,
"owner_distance": 0.0689096412306
},
{
"id": "1",
"shop_name": "唯实国际文化交流中心-美容美发",
"discount": "0.7",
"trade_type": "1",
"status": "0",
"borrow_id": "13141467427",
"lend_id": "18811791727",
"avatar": null,
"shop_distance": 1.20453200946,
"owner_distance": 0.455931831916
},
{
"id": "3",
"shop_name": "唯实国际文化交流中心-美容美发",
"discount": "0.7",
"trade_type": "1",
"status": "1",
"borrow_id": "13141467427",
"lend_id": "18811791727",
"avatar": null,
"shop_distance": 1.20453200946,
"owner_distance": 0.455931831916
},
{
"id": "4",
"shop_name": "唯实国际文化交流中心-美容美发",
"discount": "0.7",
"trade_type": "1",
"status": "5",
"borrow_id": "13141467427",
"lend_id": "18811791727",
"avatar": null,
"shop_distance": 1.20453200946,
"owner_distance": 0.455931831916
},
{
"id": "5",
"shop_name": "唯实国际文化交流中心-美容美发",
"discount": "0.7",
"trade_type": "1",
"status": "1",
"borrow_id": "13141467427",
"lend_id": "18811791727",
"avatar": null,
"shop_distance": 1.20453200946,
"owner_distance": 0.455931831916
}
]
}
```