### card/Add_Record_C `POST`
参数|定义
---|---
borrow_id|借主
borrow_name|借主的nickname
lend_id|卡主
lend_name|卡主的nickname
card_id|要借的卡的id

返回结果
```json
{
   "status":1,
   "message":""
}
```

### card/Update_Record_C `POST`
参数|定义
---|---
id|借卡记录的id
status|要修改记录的状态(3=取消申请，2=申请借卡,1=归还,-1=借出，-2=同意借卡，-3=拒绝借卡)

返回结果
```json
{
   "status":1,
   "message":""
}
```