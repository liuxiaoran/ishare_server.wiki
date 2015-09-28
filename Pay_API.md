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

### weixin/Weixin_Pay_C`POST`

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
  "data": {
    "appid": "wxad764577c14a3817",
    "noncestr": "f38ef94c67280d4f5752b736197d06d2",
    "package": "Sign=WXPay",
    "partnerid": "1241961602",
    "prepayid": null,
    "timestamp": 1443433365,
    "sign": "8901371983B60D781F17715FE13F7139"
  }
}
```