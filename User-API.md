### /user/login `POST`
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
### /user/register `POST`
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
参数|定义
---|---
add|json array -> [{"phone":18500138081}]
del|json array -> [{"phone":18500138081}]
响应：
```json
{
    "status": 0,   
    "message": "success"
}
```
