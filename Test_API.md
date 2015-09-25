### test/Check_Version_C `POST`

参数|定义
---|---
openid|wechat id
phone_type|手机类型（1=安卓，0=ios）

响应：
```json
{
    "status": 0,   
    "message": "success",
    "data": null
}
```

### test/Test_Register_C`POST`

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
                 "uid":1,
                 "key":"asd4562",
           }
}
```

### test/Test_Login_C`POST`

参数|定义
---|---
phone|手机号
pwd|密码
phone_type|手机类型

响应：
```json
{
    "status": 0,   
    "message": "success",
    "data":{
                 "uid":1,
                 "key":"asd4562",
                 "phone":"12345667890",
                 "nickname":"**",
                 "avatar":"1s43rdf5t4",
                 "lastest_login_time":"2014-05-06 11:12:13",
                 "gender":"男",
                 "real_name":"",
                 "per_photo":"",
                 "id_facade":"",
                 "id_back":"",
                 "work_unit":"",
                 "work_card":"",
                 "check_credit":1
           }
}
```