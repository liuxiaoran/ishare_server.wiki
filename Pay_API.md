### pay/Get_Pay_Detail_C`POST`

参数|定义
---|---
uid|用户id
key|session_key
order_id|订单号

响应：
```json
{
    "status": 0,   
    "message": "success",
    "data":{
                 "wallet":100,
                 "pay":200,
                 "out_trade_no":"12345667890(流水号)",
           }
}
```