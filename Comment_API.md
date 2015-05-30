#### 用户评论 /user/Comment POST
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