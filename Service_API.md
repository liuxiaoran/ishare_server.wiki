### chat/Add_Service_Chat_C`POST`
参数|定义
---|---
to_user|接收消息方openid
content|内容
content_type|内容类型(1=文字，2=图片，3=语言)

返回结果:
```json
{
    "status": 0,   
    "message": "success",
    "data":null
}
```

### JPush推送：（发送者的昵称，发送的内容，额外字段），下面是Extra字段的定义
参数|定义
---|---
type|发送的类型（1=聊天，2=订单状态改变，3=审核信用，4=客服）
data（json格式）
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