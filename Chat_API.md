### chat/Add_Chat_C`POST`
参数|定义
---|---
to_user|接收消息方openid
type|发送的类型：1=聊天，2=订单状态改变，3=审核信用
content|内容
content_type|内容类型(1=文字，2=图片，3=语言)
card_id|卡的id
card_type|借卡记录的类型，1为从分享中借的卡(即从已有卡中借的)，2为从找卡请求中的借卡
is_owner|是否是卡主（1=卡主，0=不是）

名字待商榷
返回结果:
```json
{
    "status": 0,   
    "message": "success",
    "data":{
          "order_id":12
    }
}
```
### JPush推送：（发送者的昵称，发送的内容，额外字段），下面是Extra字段的定义
参数|定义
---|---
type|发送的类型（1=聊天，2=订单状态改变，3=审核信用，4=客服,5=价格改变， 6=下线通知,7=提现，8=再借一次）
data（json格式）
```json  
{ 
    // type=1
    "order_id": 0,   
    "time": "*****",
    "chat_message":{
        "type":1(文字)/2(图片)/3(语音),
        "content":"hello xiaoke",
        "from_name":"xiaoke"
     } 
}
```

```json
{
    //type=2
    "order_id": 0,   
    "time": "*****",
    "order_status":2
}
```

```json
{
     //type=3
    "check_status":1,
    "real_name_check": 0,   
    "per_photo_check": 1,  //通过
    "id_facade_check": 0,   
    "work_card_check": 0,   
    "work_unit_check": 0,   
}
```

```json
{
    // type=4
    "time": "*****",
    "chat_message":{
        "type":1(文字)/2(图片)/3(语音),
        "content":"hello xiaoke"
     } 
}
```
```json
{
    // type=5
        "order_id":5(支付金额改变),
        "status":"hello xiaoke",
        "old_pay":12,
        "new_pay":12,
        "time":2009-09-09 12:12:12
    
}
```
```json
{
  // type=6
  "key":"*******",
  "last_login_time":""
}
```
```json
{
  // type=7(提现)
  "time":"*******",
  "money":""
}
```
```json
{
  //type=8
    "new_order_id": 0,   
    "time": "*****",
    "old_order_id":1
  

}
```

### chat/Query_Chat_C`GET`
参数|定义
---|---
order_id|订单id
to_uid|聊天对方的uid
time|查询时间点之前的聊天记录
size|条数
返回结果:
```json
{
    "status": 0,   
    "message": "success"
    "data": [
                     {
                        "id":505,
                        "order_id":161,
                        "card_id":193,
                        "card_type":1,
                        "from_user":"oyIsQt3cJEVQEK4-dFdD1M__tPQk",
                        "to_user":"oyIsQt3cJEVQEK4-dFdD1M__tPQk",
                        "type":1,
                        "content":"Hello world",
                        "time":"2015-06-30 03:24:59",
                        "status":1,
                     },

         ]
}
```

### chat/Get_Chat_C`GET`
参数|定义
---|---
card_id|卡id
last_chatid|上次取得的最老一条chatid
size|条数
返回结果:
```json
{
    "status": 0,   
    "message": "success"
    "data": [
                     {
                        "id":505,
                        "order_id":161,
                        "card_id":193,
                        "card_type":1,
                        "from_user":"oyIsQt3cJEVQEK4-dFdD1M__tPQk",
                        "to_user":"oyIsQt3cJEVQEK4-dFdD1M__tPQk",
                        "type":1,
                        "content":"Hello world",
                        "time":"2015-06-30 03:24:59",
                        "status":1,
                     },

         ]
}
```