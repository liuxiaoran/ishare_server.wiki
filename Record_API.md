### record/Record_C/add POST(添加借卡记录)
参数|定义
---|---
borrow_id|借主的id
lend_id|卡主的id
card_id|卡的id, 若从分享中借卡，则为share_items的id，若从求卡中借卡，则为request_card的id
type|订单的类型, 1表示从分享中借卡，2表示从求卡中借卡

```json
{
    "status": 0,
    "message": "success",
}

{
    "status": 1,
    "message": "borrow_id不能与lend_id相同",
}
```

### record/Record_C/update POST(更新借卡记录)
参数|定义
---|---
id|借卡记录的id
status|借卡记录的状态 (0=意外结束交易, 1=请求借卡过程, 2=同意借卡, 3=已还卡, 4付款, 5确认收款)

```json
{
    "status": 0,
    "message": "success",
}
```

### record/Record_C/get POST(获取借卡记录)
参数|定义
---|---
borrow_id|借主的id
lend_id|卡主的id (borrow_id 和 lend_id 二选一)
longitude|用户的经度
latitude|用户的纬度
type|借卡记录的类型 (暂时未区分，返回所有类型的借卡记录)
page_size|页数
page_num|每页的个数

```json
{
"status": 0,
"message": "success",
"data": [
{
"id": "1",
"shop_name": "唯实国际文化交流中心-美容美发",
"shop_img": "",
"discount": "0.7",
"trade_type": "1",
"status": "0",
"borrow_id": "13141467427",
"borrow_name": "张三",
"borrow_avatar": null,
"lend_id": "18811791727",
"lend_name":"李四",
"lend_avatar":null,
"lend_distance": 0.455931831916,
"shop_distance": 1.20453200946,
"t_apply": "2015-05-26 16:54:03",
"t_agree": "2015-05-26 16:54:03",
"t_return": "2015-05-26 16:54:03",
"t_pay": "2015-05-26 16:54:03",
"t_ver_pay": "2015-05-26 16:54:03",
"t_cancel": "2015-05-26 16:54:03",
}
]
}
```


#### /record/Record_C/get_by_id   POST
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