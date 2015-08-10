### record/Get_Record_C POST(获取借卡记录)
参数|定义
---|---
order_id|卡的id

```json
{
  "status": 0,
  "message": "success",
  "data": [
                     {
                       "id": 210,
                        "shop_name": "唯实国际文化交流中心-美容美发",
                        "shop_img": {
                                              0: "http://7xixyl.com1.z0.glb.clouddn.com/oyIsQt_qe34G6HvKRLzoq6fTE-dEcard1433422164822"
                                    },
                        "shop_location": "东城区永定门外大街101号百荣世贸商城1期4楼A区中厅南侧",
                        "shop_longitude": 119.89324,
                        "shop_latitude": 38.928734,
                        "discount": 7,
                        "trade_type": 3,
                        "status": 0,
                        "borrow_id": "oyIsQt3cJEVQEK4-dFdD1M__tPQk",
                        "borrow_name": "张三",
                        "borrow_gender": "男",
                        "lend_id": "oyIsQt3cJEVQEK4-dFdD1M__tPQk",
                        "lend_name":"李四",
                        "lend_avatar":null,
                        "t_apply": "2015-05-26 16:54:03",
                        "t_agree": "2015-05-26 16:54:03",
                        "t_return": "2015-05-26 16:54:03",
                        "t_pay": "2015-05-26 16:54:03",
                        "t_ver_pay": "2015-05-26 16:54:03",
                        "t_cancel": "2015-05-26 16:54:03",
                        "card_type": 1,
                        "last_chat": "Hello world!",
                        "last_chat_time": "2015-05-26 16:54:03",
                     },
         ]
}

```

### record/Get_Card_Record_C POST(获取借卡记录)
参数|定义
---|---
card_id|卡的id
borrow_id|借卡用户的id
lend_id|卡主的id

```json
{
  "status": 0,
  "message": "success",
  "data": [
                     {
                       "id": 210,
                        "shop_name": "唯实国际文化交流中心-美容美发",
                        "shop_img": {
                                              0: "http://7xixyl.com1.z0.glb.clouddn.com/oyIsQt_qe34G6HvKRLzoq6fTE-dEcard1433422164822"
                                    },
                        "shop_location": "东城区永定门外大街101号百荣世贸商城1期4楼A区中厅南侧",
                        "shop_longitude": 119.89324,
                        "shop_latitude": 38.928734,
                        "discount": 7,
                        "trade_type": 3,
                        "status": 0,
                        "borrow_id": "oyIsQt3cJEVQEK4-dFdD1M__tPQk",
                        "borrow_name": "张三",
                        "borrow_gender": "男",
                        "lend_id": "oyIsQt3cJEVQEK4-dFdD1M__tPQk",
                        "lend_name":"李四",
                        "lend_avatar":null,
                        "t_apply": "2015-05-26 16:54:03",
                        "t_agree": "2015-05-26 16:54:03",
                        "t_return": "2015-05-26 16:54:03",
                        "t_pay": "2015-05-26 16:54:03",
                        "t_ver_pay": "2015-05-26 16:54:03",
                        "t_cancel": "2015-05-26 16:54:03",
                        "card_type": 1,
                        "last_chat": "Hello world!",
                        "last_chat_time": "2015-05-26 16:54:03",
                     },
         ]
}

```

### record/Get_Request_Record_C POST(获取借卡记录)
参数|定义
---|---
request_id|请求卡的id
borrow_id|借卡用户的id
lend_id|卡主的id

```json
{
  "status": 0,
  "message": "success",
  "data": [
                     {
                       "id": 210,
                        "shop_name": "唯实国际文化交流中心-美容美发",
                        "shop_img": {
                                              0: "http://7xixyl.com1.z0.glb.clouddn.com/oyIsQt_qe34G6HvKRLzoq6fTE-dEcard1433422164822"
                                    },
                        "shop_location": "东城区永定门外大街101号百荣世贸商城1期4楼A区中厅南侧",
                        "shop_longitude": 119.89324,
                        "shop_latitude": 38.928734,
                        "discount": 7,
                        "trade_type": 3,
                        "status": 0,
                        "borrow_id": "oyIsQt3cJEVQEK4-dFdD1M__tPQk",
                        "borrow_name": "张三",
                        "borrow_gender": "男",
                        "lend_id": "oyIsQt3cJEVQEK4-dFdD1M__tPQk",
                        "lend_name":"李四",
                        "lend_avatar":null,
                        "t_apply": "2015-05-26 16:54:03",
                        "t_agree": "2015-05-26 16:54:03",
                        "t_return": "2015-05-26 16:54:03",
                        "t_pay": "2015-05-26 16:54:03",
                        "t_ver_pay": "2015-05-26 16:54:03",
                        "t_cancel": "2015-05-26 16:54:03",
                        "card_type": 1,
                        "last_chat": "Hello world!",
                        "last_chat_time": "2015-05-26 16:54:03",
                     },
         ]
}

```

### record/Update_Record_C POST(更新借卡记录)
参数|定义
---|---
id|借卡记录的id
status|借卡记录的状态 (2=同意借卡(已借卡), 3=已还卡, 4付款, 5确认收款)
to_id|待柯展更新

```json
{
    "status": 0,
    "message": "success",
}
```

### record/Get_Record_List_C POST(获取动态)
参数|定义
---|---
longitude|用户的经度
latitude|用户的纬度
page_size|页数
page_num|每页的个数

```json
{
  "status": 0,
  "message": "success",
  "data": [
                     {
                        "id": 210,
                        "shop_name": "唯实国际文化交流中心-美容美发",
                        "shop_img": {
                                              0: "http://7xixyl.com1.z0.glb.clouddn.com/oyIsQt_qe34G6HvKRLzoq6fTE-dEcard1433422164822"
                                    },
                        "shop_location": "东城区永定门外大街101号百荣世贸商城1期4楼A区中厅南侧",
                        "shop_longitude": 119.89324,
                        "shop_latitude": 38.928734,
                        "discount": 7,
                        "trade_type": 3,
                        "status": 0,
                        "borrow_id": "oyIsQt3cJEVQEK4-dFdD1M__tPQk",
                        "borrow_name": "张三",
                        "borrow_gender": "男",
                        "lend_id": "oyIsQt3cJEVQEK4-dFdD1M__tPQk",
                        "lend_name":"李四",
                        "lend_avatar":null,
                        "t_apply": "2015-05-26 16:54:03",
                        "t_agree": "2015-05-26 16:54:03",
                        "t_return": "2015-05-26 16:54:03",
                        "t_pay": "2015-05-26 16:54:03",
                        "t_ver_pay": "2015-05-26 16:54:03",
                        "t_cancel": "2015-05-26 16:54:03",
                        "card_type": 1,
                        "last_chat": "Hello world!",
                        "last_chat_time": "2015-05-26 16:54:03",
                     },
         ]
}

```


### record/Get_Card_Record_C POST(获取动态)
参数|定义
---|---
card_id|用户的经度
borrow_id|用户的纬度
lend_id|页数

```json
{
  "status": 0,
  "message": "success",
  "data": [
                     {
                        "owner": "oyIsQtxPMgr1WyeIEGxUlg_TZYhc",
                        "shop_name": "唯实国际文化交流中心-美容美发",
                        "ware_type": 0,
                        "discount": 7,
                        "trade_type": 3,
                        "shop_location": "东城区永定门外大街101号百荣世贸商城1期4楼A区中厅南侧",
                        "shop_img": [
                                                "http://7xixyl.com1.z0.glb.clouddn.com/oyIsQt_qe34G6HvKRLzoq6fTE-dEcard1432807215673",
                                                "http://7xixyl.com1.z0.glb.clouddn.com/oyIsQt_qe34G6HvKRLzoq6fTE-dEcard1432807215673"
                                     ]
                        "rating_average": 2.75,
                        "rating_num": 8,
                        "lend_count": "10",
                        "open_id": "oyIsQt3cJEVQEK4-dFdD1M__tPQk",
                        "nickname": "kezhan",
                        "gender": "女",
                        "avatar":"",
                        "open_id1": "oyIsQt3cJEVQEK4-dFdD1M__tPQk",
                        "nickname1": "kezhan",
                        "gender1": "女",
                        "avatar1":"",
                        "id":193,
                        "card_id": 46,
                        "type": 1,
                        "status": 0,
                        "t_agree": "2015-05-26 16:54:03",
                        "t_return": "2015-05-26 16:54:03",
                        "t_pay": "2015-05-26 16:54:03",
                        "t_ver_pay": "2015-05-26 16:54:03",
                     },
         ]
}

```