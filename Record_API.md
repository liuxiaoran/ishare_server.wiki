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

### card/Update_Record_C `POST`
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