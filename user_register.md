### 请求地址
/user/register

### 请求方法
post

### 请求参数

|参数|必要|数据类型|描述|
|---|---|---|---|
|pet_name|true|string|宠物名称|
|password|true|string|密码|
|mail|true|string|邮箱|
|bluetooth|true|string|蓝牙设备唯一标识|
|pet_type|true|string|宠物类型|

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
    is_success: false,
    message: xxx
}
```