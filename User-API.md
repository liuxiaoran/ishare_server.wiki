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
参数|定义|类型
---|---|---
add(可选)|要添加的联系人|json array -> [{"name":mary,"phone":18500138081}]
del(可选)|要删除的联系人|json array -> [{"name":mary,"phone":18500138081}]

响应：
```json
{
    "status": 0,   
    "message": "success"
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



