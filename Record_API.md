### record/Record_C/add (添加借卡记录)
参数|定义
---|---
borrow_id|借主的id
lend_id|卡主的id
card_id|卡的id

```json
{
    "status": 0,
    "message": "success",
}
```

### record/Record_C/update(更新借卡记录)
参数|定义
---|---
id|借卡记录的id
status|借卡记录的状态 (1=申请借卡, 2=取消申请, 3=未归还(确认拿卡), 4=借卡人还卡, 5=借卡人还款,-1=同意借卡, -2=拒绝借卡, -3=卡主借出卡, -4=未付款(确认还卡), -5=卡主确认收款, 0=意外结束交易)

```json
{
    "status": 0,
    "message": "success",
}
```

### record/Record_C/get(获取借卡记录)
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
"id": "2",
"shop_name": "元泽美发",
"discount": "0.9",
"trade_type": "1",
"status": "1",
"borrow_id": "18811791727",
"lend_id": "18811791727",
"avatar": "avatar_test",
"shop_distance": 0.308371296578,
"owner_distance": 0.0689096412306
},
{
"id": "1",
"shop_name": "唯实国际文化交流中心-美容美发",
"discount": "0.7",
"trade_type": "1",
"status": "0",
"borrow_id": "13141467427",
"lend_id": "18811791727",
"avatar": null,
"shop_distance": 1.20453200946,
"owner_distance": 0.455931831916
},
{
"id": "3",
"shop_name": "唯实国际文化交流中心-美容美发",
"discount": "0.7",
"trade_type": "1",
"status": "1",
"borrow_id": "13141467427",
"borrow_name": "张三"
"borrow_avatar": null,
"lend_id": "18811791727",
"lend_name": "李四"
"lend_avatar": null;
"lend_distance": 0.455931831916
"shop_distance": 1.20453200946,
},
{
"id": "4",
"shop_name": "唯实国际文化交流中心-美容美发",
"discount": "0.7",
"trade_type": "1",
"status": "5",
"borrow_id": "13141467427",
"lend_id": "18811791727",
"avatar": null,
"shop_distance": 1.20453200946,
"owner_distance": 0.455931831916
},
{
"id": "5",
"shop_name": "唯实国际文化交流中心-美容美发",
"discount": "0.7",
"trade_type": "1",
"status": "1",
"borrow_id": "13141467427",
"lend_id": "18811791727",
"avatar": null,
"shop_distance": 1.20453200946,
"owner_distance": 0.455931831916
}
]
}
```