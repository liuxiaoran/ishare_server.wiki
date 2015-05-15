### chat/Add_Chat_C`POST`
参数|定义
---|---
from_phone|发生者手机号
to_phone|店的名称
content|店的经度
image|店的纬度   
time|卡的类型（0:充值卡,1：会员卡）
share_type|可见人群（0:一度好友，1:二度好友，2:所有人）例如["0","1"]

返回结果:
```json
{
    "status": 0,   
    "message": "success"
}
```