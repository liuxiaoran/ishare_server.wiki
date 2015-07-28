### record/Get_Record_C POST(获取借卡记录)
参数|定义
---|---
card_id|卡的id
borrow_id|借主的id
lend_id|卡主的id

```json
{
  "status": 0,
  "message": "success",
  "data": [
                     {
                        "owner": "oyIsQtxPMgr1WyeIEGxUlg_TZYhc",
                        "shop_name": "唯实国际文化交流中心-美容美发",
                        "ware_type": "0",
                        "discount": "7.5",
                        "trade_type": "1",
                        "shop_location": "知春路25号丽亭华苑酒店1楼3号",
                        "img": [
                                      "http://7xixyl.com1.z0.glb.clouddn.com/oyIsQt_qe34G6HvKRLzoq6fTE-dEcard1432807215673",
                                      "http://7xixyl.com1.z0.glb.clouddn.com/oyIsQt_qe34G6HvKRLzoq6fTE-dEcard1432807215673",
                               ],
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

### record/Get_Record_List_C POST(获取借卡记录)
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


### *record/Record_C/get_by_id   POST
参数|定义
---|---
id|记录的id

```json
{
"status": 0,
"message": "success",
"data": {
"id": "1",
"borrow_id": "oyIsQtxPMgr1WyeIEGxUlg_TZYhc",
"lend_id": "oyIsQt8l9QupElMamo7Ww6ixk1FE",
"status": "0",
"t_apply": "2015-05-26 16:54:03",
"t_agree": "2015-05-26 16:54:03",
"t_return": "2015-05-26 16:54:03",
"t_pay": "2015-05-26 16:54:03",
"t_ver_pay": "2015-05-26 16:54:03",
"t_cancel": "2015-05-26 16:54:03",
"shop_name": "唯实国际文化交流中心-美容美发",
"ware_type": "0",
"trade_type": "1",
"discount": "0.7",
"shop_img": [
"http:\/\/7xixyl.com1.z0.glb.clouddn.com\/oyIsQt_qe34G6HvKRLzoq6fTE-dEcard1432807215673"
],
"borrow_name": "柯展",
"borrow_avatar": "http:\/\/wx.qlogo.cn\/mmopen\/Ht2TFleMw6ut8T6Yt70QnGZZGxxphMX8jgqqIdQgHPUFSfGN98RfNRG15vVMxtoGviaxKDCZ5PU8BgojFzd7l8yKh2ZkbtTep\/0",
"lend_name": "源初",
"lend_avatar": "http:\/\/wx.qlogo.cn\/mmopen\/hD0JE9DxKuVFVjvyH4m5cEwWCpa6gTOg5UetTfQMWLibN1ibKRRL5Xt8eya56Y2V10cJpfibJ02tvTkwRC22x7KibjAdbhR0HzfF\/0"
}
}
```

#### /record/Record_C/is_exist   POST
参数|定义
---|---
card_id|request_card的id或share_items的id
borrow_id|借方的open_id
lend_id|卡主的open_id

返回结果
```json
{
    "status": 0,
    "message": "success",
    "data": [
     {
"id": "144",
"borrow_id": "oyIsQt204g4Y9IkBrq3WMRP8juUs",
"lend_id": "oyIsQt_qe34G6HvKRLzoq6fTE-dE",
"status": "2",
"t_apply": "2015-06-06 10:28:50",
"t_cancel": null,
"t_agree": null,
"t_return": null,
"t_pay": null,
"t_ver_pay": null,
"shop_name": "东方名剪(沙河店)",
"ware_type": "1",
"trade_type": "1",
"discount": "6.5",
"borrow_name": "杨俊林",
"borrow_avatar": "http:\/\/wx.qlogo.cn\/mmopen\/nua0lvd6eyoYGRUZWdomqvVFGT7Td3egD8HH4SlFiab7EJyYm9Om4h2163UicVdrEcwItHuc7yXPsDWWhN6fGZ5D3vQ3vaIjrU\/0",
"lend_name": "刘笑然",
"lend_avatar": "http:\/\/7xixyl.com1.z0.glb.clouddn.com\/oyIsQt_qe34G6HvKRLzoq6fTE-dEavatar1433561730766"
}
    ]
}


{
    "status": 1,
    "message": "no such record",
}
```