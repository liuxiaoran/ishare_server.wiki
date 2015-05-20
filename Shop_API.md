### shop/Query_Shop_Sort_Composite_C `GET`
参数|定义
---|---
keyword|查找内容
longitude|经度
latitude|纬度
page_num|页数
page_size|每页显示个数

返回结果
```json
{
  "status":1,
  "message":"**",
  "data":[
                     {
                        "shop_name":"**",
                        "shop_location(商店位置)":"**",
                        "shop_longitude(商店经度)":135.7555,
                        "shop_latitude(商店纬度)":135.7555,
                        "shop_distance":12.23,
                     },

         ]
}

```