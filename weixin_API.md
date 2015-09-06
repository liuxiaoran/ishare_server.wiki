### weixin/Weixin_Login_C `POST`
这个接口的返回值需要app解耦

参数|定义
---|---
code|从微信上获得的code
phone_type|手机类型（1=安卓，0=ios）

响应：
```json
{
    "status": 0,   
    "message": "success",
    "data(新用户部分字段没有)":{
                 "key":"asd4562",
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