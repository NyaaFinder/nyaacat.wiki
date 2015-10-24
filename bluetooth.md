### 请求地址
/bluetooth

### 请求方法
put

### 请求参数

|参数|必要|数据类型|描述|
|---|---|---|---|
|identifier|true|string|宠物设备标识|
|rssi|true|string|信号强度|
|lng|true|string|经度|
|lat|true|string|纬度|
|timestamp|true|string|时间戳|

### 描述

### 返回结果

正常返回结果:

```json
{
    is_success: true,
    token: 'xxxxxxxxx'
}
```

错误返回结果:

```json
{
   { is_success: true,
     position: { } 
    }
}
```