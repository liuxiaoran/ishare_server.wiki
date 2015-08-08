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
### JPush推送：（发送者的昵称，发送的内容，额外字段），下面是额外字段的定义
参数|定义
---|---
from_gender|发送者的性别
from_user|发送者的open_id
from_avatar|发送者的头像
type|发送的类型（0=发送聊天文字，1=发送聊天图片，2=发送聊天语音，3=发送订单状态改变通知，4=发送个人信用审核结果，5=发送客服聊天文字，其中1，2为预留）
time|发送的时间
order_id|发送的订单号
card_id|发送的卡id
card_type|发送卡的类型（card_type=1，card_id是分享卡的id， card_type=2是card_id是请求卡的id）
real_name_check|真实姓名审核（0=未通过，1=通过）
per_photo_check|个人照片审核
id_facade_check|身份证正面审核
work_unit_check|工作单位审核
work_card_check|工牌审核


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