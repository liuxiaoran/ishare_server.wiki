### collection/Add_Collection_C`POST`
参数|定义
---|---
card_id|卡的id
```

返回结果:
```json
{
    "status": 0,   
    "message": "success"
    "data":"[
           id(收藏条目的id):8
           ]"
}
```
```
{
    "status": -2,   
    "message": "卡已收藏"
}
```
### collection/Delete_Collection_C `POST`
参数|定义
---|---
collection_id|要删除收藏的id

返回结果
```json
{
  "status": 0,
  "message":"success",
}
```
### collection/Get_Collection_C `POST`
参数|定义
---|---
page_num|请求的页数
page_size|请求的每页的个数

返回结果
```json
{
  "status": 0,
  "message":"success",
  "data":[
              { 
                 "collection_id": 46,
                 "owner_id": "oyIsQtxPMgr1WyeIEGxUlg_TZYhc",
                 "shop_name": "元泽美发",
                 "ware_type": 0,
                 "discount": 7.5,
                 "trade_type": 1,
                 "shop_location":"知春路25号丽亭华苑酒店1楼3号",
                 "shop_longitude": 116.352006,
                 "shop_latitude": 39.983037,
                 "img":["http://7xixyl.com1.z0.glb.cloud","http://7xixyl.com1.z0.glb.clouddn.com/"],
                 "rating_average": 0.000,
                 "rating_num": 0,
                 "comment_num": null,
                 "lend_count: 0
              },
         ]
}