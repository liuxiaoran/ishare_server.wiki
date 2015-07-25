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
card_id|int|卡的id
rating|float|该条评论的评分

返回值
```json
{
    "status": 0,
    "message": "success"
}
```

#### 获取该卡片的用户评价信息  /comment/Get_Comment_C POST
对同一张卡，一个用户只会返回一条评论，即便这个用户发表了多条评论，目前逻辑为返回最早发表的评论

参数名称|数据类型|备注
---|---|---
card_id|int|卡的id
page_num|int|页码
page_size|int|页面的大小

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
            "comment": "这个卡很不错",
            "rating": "3.5",
            "time": "2015-05-30 19:27:13",
            "nickname": "杨俊林",
            "avatar": "http://wx.qlogo.cn/mmopen/nua0lvd6eyoYGRUZWdomqvVFGT7Td3egD8HH4SlFiab7EJyYm9Om4h2163UicVdrEcwItHuc7yXPsDWWhN6fGZ5D3vQ3vaIjrU/0",
            "gender": "男",
        },
    ]
}
```