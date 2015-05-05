### Login `POST`
参数|定义
---|---
phone|手机号
password|密码

响应：
```json
{
    "status": 0,   
    "message": "success"
}
```

### Register `GET`
参数|定义
---|---
phone|手机号
password|密码

响应：
```json
{
    "status": 0,   
    "message": "success"
}
```

### /UpdateContact `POST`
此方法body部分为JSON字符串

例子
```
{
    "user_phone": "here is user phone",
    "contacts": [{
        "name": "路人甲",
        "phone": "15512345678"
    }, {
        "name": "路人乙",
        "phone": "15587654321"
    }]
}
```

响应：
```json
{
    "status": 0,   
    "message": "success",
    "friends": [{"name":"mary","phone":"1314146747"}],
    "invite_friends": [{"name":"mary","phone":"1314146747"}]
}
```

### /FriendContacts `GET`
参数|定义
---|---
phone|手机号

响应：
```json
{
   "friends": [{"name":"mary","phone":"1314146747"}]
}
```

### /InviteFriendContacts `GET`
参数|定义
---|---
phone|手机号
   
响应：
```json
{
  "friends": [{"name":"mary","phone":"1314146747"}]
}
```



