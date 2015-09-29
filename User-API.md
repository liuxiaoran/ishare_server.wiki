### user/Login_C `POST`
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

### user/Query_User_C `GET`

响应：
```json
{
    "status": 0,   
    "message": "success",
    "data":{
                 "phone":"12345667890",
                 "nickname":"**",
                 "avatar":"1s43rdf5t4",
                 "gender":"男",
                 "real_name":"",
                 "per_photo":"",
                 "id_facade":"",
                 "id_back":"",
                 "work_unit":"",
                 "work_card":"",
                 "check_credit":1111111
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



### user/Update_Credit_C `POST`
参数|定义
---|---
real_name|真实姓名（可选）
per_photo|个人照片（可选）
id_facade|身份证照片1（可选）
id_back|身份证照片2 （可选）
work_unit|工作单位（可选）
work_card|工牌（可选）

响应：
```json
{
    "status": 0,   
    "message": "success",
}
```

### user/Get_Credit_C `POST`

响应：
```json
{
    "status": 0,   
    "message": "success",
    "data": :{
                 "real_name":"",
                 "per_photo":"",
                 "id_facade":"",
                 "check_credit":1111111
           }
}
```


