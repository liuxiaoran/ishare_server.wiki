### collection/Add_Location_C`POST`
参数|定义
---|---
longitude|经度
latitude|纬度
location|地址
time|取卡时间

返回结果:
```json
{
    "status": 0,   
    "message": "success"
}
```
### collection/Delete_Location_C `POST`
参数|定义
---|---
id|要删除地址的id

返回结果
```json
{
  "status": 0,
  "message":"success",
}
```
### collection/Get_Location_C `POST`
返回结果
```json
{
  "status": 0,
  "message":"success",
  "data":[
             {
                "id": 1,
                "open_id": "oyIsQtxPMgr1WyeIEGxUlg_TZYhc",
                "latitude": "39.980353",
                "longitude": "116.345338",
                "location": "盈都大厦",
                "time": "9:00-18:00"
             },
         ]
}
```

### collection/Update_Location_C `POST`
参数|定义
---|---
longitude|经度
latitude|纬度
location|地址
time|取卡时间

返回结果
```json
{
  "status": 0,
  "message":"success",
}