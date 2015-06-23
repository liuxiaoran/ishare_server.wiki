#### 用户发表评论 /comment/Add_Comment_C POST
参数名称|数据类型|备注
---|---|---
card_id|int|评论的卡的id
open_id|string|评论用户的id
comment|string|评论内容
rating|float|用户评分, 0-5的一位小数, 如3.5，4.5

返回值
```json
{
    "status": 0,
    "message": "success"
}
```

#### 用户更新评论 /comment/Update_Comment_C POST
(可只传递需要更新的字段)

参数名称|数据类型|备注
---|---|---
id|int|该条评论的id
comment|string|评论内容
rating|float|用户评分, 0-5的一位小数, 如3.5，4.5

返回值
```json
{
    "status": 0,
    "message": "success"
}
```

#### 用户删除评论 /comment/Delete_Comment_C POST

参数名称|数据类型|备注
---|---|---
id|int|该条评论的id

返回值
```json
{
    "status": 0,
    "message": "success"
}
```

#### 获取该卡片的用户评价信息  /comment/Delete_Comment_C POST
参数名称|数据类型|备注
---|---|---
card_id|int|卡的id
page_num|int|页码, 默认值为1
page_size|int|页面的大小, 默认值为10

返回值
```json
{
    "status": 0,
    "message": "success",
    "data": 
    [
        {
            "id": "1",
            "card_id": "48",
            "nickname": "杨俊林",
            "gender": "男",
            "avatar": "",
            "comment": "这个卡很不错",
            "rating": "3.5",
            "time": "2015-05-30 19:27:13",
        },
    ]
}
```