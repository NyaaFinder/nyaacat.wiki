### 请求地址
/user

### 请求方法
get

### 请求参数

|参数|必要|数据类型|描述|
|---|---|---|---|
|token|false|string|
|pet_id|true|int|宠物id|


### 描述
获取用户信息接口

### 返回结果

正常返回结果:

```json
{
    is_success: true,
    pet_name: '小黑',   
    pet_type: 'xxxxx', //宠物类型
    bluetooth: 'xxxxxxxxxxxxxxxxxx' //宠物佩戴的蓝牙设备标识
}

```

错误返回结果:

```json
{
    is_success: false,
    message: xxx
}
```