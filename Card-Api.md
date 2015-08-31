### card/Add_Card_C`POST`
参数|定义
---|---
owner|openid
shop_name|店的名称
ware_type|卡的类型（0:充值卡,1:会员卡）
discount|折扣
service_charge|服务费
trade_type|行业类型（0:全部,1:美容,2:美发,3:美甲,4:亲子,5:其他）
shop_location|商店位置
shop_longitude|店的经度
shop_latitude|店的纬度   
description|卡的描述
img|图片在七牛的链接
location_id|发卡人的地址id
```
{
  "img":["http://img.tupian.com","http://img.tuxiang.com"]
}
```

返回结果:
```json
{
    "status": 0,   
    "message": "success"
}
```

### card/Query_Card_Sort_C `GET`
参数|定义
---|---
distance|距离
sort_type|排序类型(0=折扣排序，1=卡主距离排序，2=店距离排序)
trade_type|行业类型
longitude|用户经度
latitude|用户纬度
page_num|页数
page_size|每页显示个数

返回结果
```json
{
  "status": 0,
  "message":"success",
  "data":[
                     {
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
                        "check_credit(用户的信用等级)":111111
                             (依次表示真实姓名，个人照片，身份证正面，身份证背面，工作单位，工牌)
                     },

         ]
}

```

### card/Query_Card_Sort_Composite_C `GET`
参数|定义
---|---
trade_type|行业类型
longitude|用户经度
latitude|用户纬度
page_num|页数
page_size|每页显示个数

返回结果
```json
{
  "status": 0,
  "message":"success",
  "data":[
                     {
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

### card/Query_Card_Sort_Distance_C`GET`
参数|定义
---|---
trade_type|行业类型（0:所有的）
longitude|经度
latitude|纬度
page_num|页数
page_size|每页显示个数

返回结果
```json
{
  "status": 0,
  "message":"**",
  "data":[
                     {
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
### card/Query_Card_Sort_Discount_C`GET`
参数|定义
---|---
trade_type|行业类型
longitude|经度
latitude|纬度
page_num|页数
page_size|每页显示个数

返回结果
```json
{
  "status": 0,
  "message":"**",
  "data":[
                    同上

         ]
}
```

### card/Search_Card_C `GET`
参数|定义
---|---
keyword|关键字
longitude|经度
latitude|纬度
page_num|页数
page_size|每页显示个数

返回结果
```json
{
  "status": 0,
  "message":"**",
  "data":[
                    同上

         ]
}


```
### card/Update_Card_C`POST`
参数|定义
---|---
id|card_id
shop_name|店的名称
shop_longitude|店的经度
shop_latitude|店的纬度
ware_type|卡的类型（0:充值卡,1：会员卡）
discount|折扣
service_charge|服务费
trade_type|行业类型（1:美容,2:美发,3:美甲,4:亲子,5:其他）
shop_location|商店位置文字描述
description|卡的描述
img|图片在七牛的链接
location_id|发卡人的地址id

返回结果:
```json
{
    "status": 0,   
    "message": "success"
}
```


### card/Query_Card_I_Share `POST`
参数|定义
---|---
page_num|页数
page_size|每页的个数

返回结果
```json
{
  "status":0,
  "message":"***",
  "data":[
                      {
                        "id": 192,
                        "owner": "oyIsQtxPMgr1WyeIEGxUlg_TZYhc",
                        "shop_name": "审美造型(田村店)",
                        "ware_type": 0,
                        "discount": 7,
                        "service_charge": 5,
                        "trade_type": 1,
                        "shop_location": "北京市海淀区畅茜园景宜里12-9",
                        "shop_longitude": 116.257288,
                        "shop_latitude": 39.935744,
                        "location_id": 1,
                        "owner_location":"*****",
                        "owner_longitude":111.222,
                        "owner_latitude":40.11,
                        "description": "太优惠了",
                        "time": "2015-05-21 06:00:00",
                        "img": { 
                            "http://7xixyl.com1.z0.glb.clouddn.com/oyIsQtxPMgr1WyeIEGxUlg_TZYhccard1435146598897"
                            "http://7xixyl.com1.z0.glb.clouddn.com/oyIsQtxPMgr1WyeIEGxUlg_TZYhccard1435146598913"
                        },
                        "rating_average": 0.000,
                        "rating_num": 0,
                        "comment_num": 0,
                        "lend_count": 15
                        "status":0,1,2(0:可用 1:停用 2:删除)
                     },
         ]
}
```


### card/Update_Card_Status_C ` `

参数|定义
---|---
card_id|需要删除的卡的id
status|卡的状态(0=可用，1=停用，2=删除)

返回结果
```json
{
  "status":0,
  "message":"success",
}
```
### card/Get_Card_Detail_C `GET`

参数|定义
---|---
card_id|卡的id

返回结果
```json
{
  "status":0,
  "message":"success",
  "data":{
          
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
                      
  }
   