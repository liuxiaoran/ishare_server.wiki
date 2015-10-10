### order/Get_Order_Detail_C POST(获取订单详情)
参数|定义
---|---
order_id|订单的id

响应:
```json
{
  "status": 0,
  "message": "success",
  "data": {
                     
                         "card":{
                             "card_id":1,
                             "card_type": 1（分享）/2(请求),
                             "shop_name": "唯实国际文化交流中心-美容美发",
                             "shop_img": [
                                         "http://7xixyl.com1.z0.glb.clouddn.com/oyIsQt_qe34G6HvKRLzoq6fTE"
                                    ],
                             "shop_location": "东城区永定门外大街101号百荣世贸商城1期4楼A区中厅南侧",
                             "shop_longitude": 119.89324,
                             "shop_latitude": 38.928734,
                             "discount": 7(only has if card_type=1),
                             "trade_type": 3,
                             "service_charge":2.5 (only has if card_type=1)
                         },
                        "order":{
                              "order_id":1,
                              "status": 0(0:交流状态,1:同意借卡状态，2：已经还卡,3:已经付款),
                              "borrow_uid": 1,
                              "borrow_name": "张三",
                              "borrow_gender": "男",
                              "borrow_avatar":"",
                              "borrow_phone":"1221212",
                              "lend_uid": 2,
                              "lend_name":"李四",
                              "lend_gender":"女",
                              "lend_avatar":"",
                              "lend_phone":"12121212",
                              "t_agree": "2015-05-26 16:54:03",
                              "t_return": "2015-05-26 16:54:03",
                              "t_pay": "2015-05-26 16:54:03",
                              "pay":300
                        }
  
                   
         }
}

```

### order/Card_Order_Exist_C POST(分享的卡是否存在订单)
参数|定义
---|---
card_id|卡的id
lend_id|卡主的id

```json
{
  "status": 0,
  "message": "success",
  "data": {
              "is_exist":0(not has)/1,
              "order":{
                              "order_id":1,
                              "status": 0(0:交流状态,1:同意借卡状态，2：已经还卡,3:已经付款),
                              "borrow_uid": 1,
                              "borrow_name": "张三",
                              "borrow_gender": "男",
                              "borrow_avatar":"",
                              "borrow_phone":"12121",
                              "lend_uid": 2,
                              "lend_name":"李四",
                              "lend_gender":"女",
                              "lend_avatar":"",
                              "lend_phone":"12121",
                              "t_agree": "2015-05-26 16:54:03",
                              "t_return": "2015-05-26 16:54:03",
                              "t_pay": "2015-05-26 16:54:03",
                              "pay":300
                        },
               "card":{
                             "card_id":1,
                             "shop_name": "唯实国际文化交流中心-美容美发",
                             "shop_img": [
                                         "http://7xixyl.com1.z0.glb.clouddn.com/oyIsQt_qe34G6HvKRLzoq6fTE"
                                    ],
                             "shop_location": "东城区永定门外大街101号百荣世贸商城1期4楼A区中厅南侧",
                             "shop_longitude": 119.89324,
                             "shop_latitude": 38.928734,
                             "discount": 7,
                             "trade_type": 3,
                             "service_charge":2.5 
                    }
            } 
    
}

```

### order/Request_Order_Exist_C POST(请求的卡是否存在订单)
参数|定义
---|---
request_id|请求卡的id
borrow_id|借卡用户的id
```json
{
  "status": 0,
  "message": "success",
  "data": 
            {
              "is_exist":0(not has)/1,
              "order":{
                              "order_id":1,
                              "status": 0(0:交流状态,1:同意借卡状态，2：已经还卡,3:已经付款),
                              "borrow_uid": 1,
                              "borrow_name": "张三",
                              "borrow_gender": "男",
                              "borrow_avatar":"",
                              "borrow_phone":"12121",
                              "lend_id": 2,
                              "lend_name":"李四",
                              "lend_gender":"女",
                              "lend_avatar":"",
                              "lend_phone":"212121",
                              "t_agree": "2015-05-26 16:54:03",
                              "t_return": "2015-05-26 16:54:03",
                              "t_pay": "2015-05-26 16:54:03",
                              "pay":300
                        },
               "request":{
                             "request_id":1,
                             "shop_name": "唯实国际文化交流中心-美容美发",
                             "shop_img": [
                                         "http://7xixyl.com1.z0.glb.clouddn.com/oyIsQt_qe34G6HvKRLzoq6fTE"
                                    ],
                             "shop_location": "东城区永定门外大街101号百荣世贸商城1期4楼A区中厅南侧",
                             "shop_longitude": 119.89324,
                             "shop_latitude": 38.928734,
                             "trade_type": 3,
                    }
         
           } 
         
}

```

### order/Update_Order_C POST(更新借卡记录)
参数|定义
---|---
id|借卡记录的id
status|借卡记录的状态 
pay|交易金额(可选)
```json
{
    "status": 0,
    "message": "success",
}
```

### order/Get_Order_List_C POST(获取动态)
参数|定义
---|---
city_id|城市id
longitude|用户的经度
latitude|用户纬度
page_size|页数
page_num|每页的个数

```json
{
  "status": 0,
  "message": "success",
  "data": {
      "type":1(附近的)/2(个人的动态),
      "list":[
                  {
                        "card":{
                             "card_id":1,
                             "card_type": 1（分享）/2(请求),
                             "shop_name": "唯实国际文化交流中心-美容美发",
                             "shop_img": [
                                         "http://7xixyl.com1.z0.glb.clouddn.com/oyIsQt_qe34G6HvKRLzoq6fTE"
                                    ],
                             "shop_location": "东城区永定门外大街101号百荣世贸商城1期4楼A区中厅南侧",
                             "shop_longitude": 119.89324,
                             "shop_latitude": 38.928734,
                             "discount": 7(only has if card_type=1),
                             "trade_type": 3,
                             "service_charge":2.5 (only has if card_type=1)
                         },
                        "order":{
                              "order_id":1,
                              "status": 0(0:交流状态,1:同意借卡状态，2：已经还卡,3:已经付款),
                              "borrow_uuid": 1,
                              "borrow_name": "张三",
                              "borrow_gender": "男",
                              "borrow_avatar":"",
                              "borrow_phone":"12121",
                              "lend_uid": 2,
                              "lend_name":"李四",
                              "lend_gender":"女",
                              "lend_avatar":"",
                              "lend_phone":"21212",
                              "t_agree": "2015-05-26 16:54:03",
                              "t_return": "2015-05-26 16:54:03",
                              "t_pay": "2015-05-26 16:54:03",
                              "pay":300
                        }
                }
         ]
      }
}

```

### order/Get_New_Order_List_C POST(获取动态)
参数|定义
---|---
city_id|城市id
longitude|用户的经度
latitude|用户纬度
page_size|页数
page_num|每页的个数

```json
{
  "status": 0,
  "message": "success",
  "data": {
      "type":1(附近的)/2(个人的动态),
      "list":[
                  {
                        "card":{
                             "card_id":1,
                             "card_type": 1（分享）/2(请求),
                             "shop_name": "唯实国际文化交流中心-美容美发",
                             "shop_img": [
                                         "http://7xixyl.com1.z0.glb.clouddn.com/oyIsQt_qe34G6HvKRLzoq6fTE"
                                    ],
                             "shop_location": "东城区永定门外大街101号百荣世贸商城1期4楼A区中厅南侧",
                             "shop_longitude": 119.89324,
                             "shop_latitude": 38.928734,
                             "discount": 7(only has if card_type=1),
                             "trade_type": 3,
                             "service_charge":2.5 (only has if card_type=1)
                         },
                        "order":{
                              "order_id":1,
                              "status": 0(0:交流状态,1:同意借卡状态，2：已经还卡,3:已经付款),
                              "borrow_uuid": 1,
                              "borrow_name": "张三",
                              "borrow_gender": "男",
                              "borrow_avatar":"",
                              "borrow_phone":"12121",
                              "lend_uid": 2,
                              "lend_name":"李四",
                              "lend_gender":"女",
                              "lend_avatar":"",
                              "lend_phone":"21212",
                              "t_agree": "2015-05-26 16:54:03",
                              "t_return": "2015-05-26 16:54:03",
                              "t_pay": "2015-05-26 16:54:03",
                              "pay":300
                        }
                }
         ]
      }
}

```

### order/Update_Pay_C POST(修改交易金额)
参数|定义
---|---
order_id|订单号
pay|交易金额

```json
{
  "status": 0,
  "message": "success",
  "data": null
}

```

### order/Get_Pay_Info `POST`
参数|定义
---|---
order_id|订单号

返回
```json
{
  "status":0,
  "message":"",
  "data":{
      "appid":"",
      "partnerid":"",
      "prepayid":"",
      "packageValue":"",
      "nonceStr":"",
      "timeStamp":"",
      "sign":""
  }
}

```

### order/Create_Order_C`POST`
参数|定义
---|---
order_id|订单号

返回
```json
{
  "status":0,
  "message":"",
  "data":{
      "order_id": 123
  }
}
```