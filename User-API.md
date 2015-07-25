### ＊user/Login_C `POST`
这个接口的返回值需要app解耦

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
                 "gender":"男",
                 "real_name":"(if has)",
                 "per_photo":"(if has)",
                 "id_facade":"(if has)",
                 "id_back":"(if has)",
                 "work_unit":"(if has)",
                 "work_card":"(if has)"
           }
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

### user/Update_Credit_C `POST`
参数|定义
---|---
real_name|真实姓名（可选）
per_photo|个人照片（可选）
idCard1|身份证照片1（可选）
idCard2|身份证照片2 （可选）
work_unit|工作单位（可选）
work_card|工牌（可选）

响应：
```json
{
    "status": 0,   
    "message": "success",
}
```

