### PublishShareItem `POST`
参数|定义
---|---
owner|持卡者手机号
shop_name|店的名称
shop_longitude|店的经度
shop_latitude|店的纬度
ware_type|卡的类型（0:充值卡,1：会员卡）
discount|折扣
trade_type|行业类型（0:美容,1:美发,2:美甲,3:电影,4:亲子,5:其他）
shop_location|商店位置
owner_available|持卡者有空时间地点
description|卡的描述
img|图片在七牛的链接
share_type|可见人群（0:一度好友，1:二度好友，2:所有人）例如["0","1"]
```
{
  "owner_available":[
                     {
                        "location":**,
                        "time":["2001-01-12","2002-03-04"],
                        "longitude":**,
                        "latitude":**
                     },

                  ]
}

```



