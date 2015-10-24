### 请求地址
/bluetooth?token=

### 请求方法
get

### 请求参数

|参数|必要|数据类型|描述|
|---|---|---|---|
|token| yes | string| |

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
     pet_coordinate: []
   }
}
```