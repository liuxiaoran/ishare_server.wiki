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
    "data":"{
           id(收藏条目的id):8
           }"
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
                 "card_id":123123,
                 "owner_id(卡主的id)":"oyIsQtxPMgr1WyeIEGxUlg_TZYhc",
                 "shop_name":"元泽美发",
                 "ware_type":1,
                 "discount":8.5,
                 "service_charge":0.06,
                 "trade_type":1,
                 "shop_location(商店位置)":"唯实国际文化交流中心-美容美发",
                 "shop_longitude(商店经度)":135.7555,
                 "shop_latitude(商店纬度)":135.7555,
                 "shop_distance":130.1,
                 "description":"一些描述",
                 "img":["http://img.tupian.com","http://img.tupian2.com"],
                 "publish_time(发卡时间)":"2014-02-10 12:23:10",
                 "owner_name":"某用户",
                 "owner_avatar":"",
                 "gender":"男",
                 "rating_average": 2.5,(0-5之间)
                 "rating_num": 0,
                 "lend_count":8,
                 "owner_longitude(卡主经度)":123.1222,
                 "owner_latitude(卡主纬度)":33.2444,
                 "available_addr":"XX公寓",
                 "owner_distance(与卡主距离)":0.456,
              },
         ]
}
```

### collection/Get_Collection_Id_C `POST`
返回结果
```json
{
  "status": 0,
  "message": "success",
  "data": {
    "card_ids": [
      10,
      11,
      40,
      41,
      43,
      44,
      45,
      46,
      47,
      48,
      49,
      50
    ]
  }
}
```