### chat/Add_Chat_C`POST`
参数|定义
---|---
from_user|发送消息方openid
to_user|接收消息方openid
type|内容类型：0=文本，1=图片，2=音频
content|内容
card_id|卡的id
＊card_type|借卡记录的类型，1为从分享中借的卡(即从已有卡中借的)，2为从找卡请求中的借卡
borrow_id|借卡人
lend_id|持卡人


名字待商榷
返回结果:
```json
{
    "status": 0,   
    "message": "success"
}
```

### chat/Query_Chat_C`GET`
参数|定义
---|---
user|用户的openid
chat|聊天对象的openid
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