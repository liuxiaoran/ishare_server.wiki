### user/Login_C `POST`
参数|定义
---|---
openid|wechat id
phone_type|手机类型（1=安卓，0=ios）

响应：
```json
{
    "status": 0,   
    "message": "success",
    "data":{
                 "key":"asd4562",
                 "phone":"12345667890",
                 "nickname":"**",
                 "avatar":"1s43rdf5t4",
                 "gender(1=男，0=女)":1
           }
}
```

### user/Register_C `POST`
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

### user/Query_User_C `GET`

响应：
```json
{
    "status": 0,   
    "message": "success",
    "data":{
                 "open_id":"asd4562",
                 "phone":"12345667890",
                 "nickname":"**",
                 "avatar":"1s43rdf5t4",
                 "gender":1
           }
}
```

### user/Update_User_C `POST`
参数|定义
---|---
phone|手机号
nickname|昵称
avatar|图片地址
gender|性别

响应：
```json
{
    "status": 0,   
    "message": "success"
}
```
### contact/Update_Contact_C `POST`
此方法body部分为JSON字符串

例子
```
{
    "host_phone": "here is user phone",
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



