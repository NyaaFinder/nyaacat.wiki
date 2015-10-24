## 地理位置信息包格式
```
{
  "identifier":"E9248807-978B-C794-99A3-FD24F65B0F98", // 宠物设备标识
  "RSSI":-92, // 信号强度
  "name":"F1n5-M4-P6t-plusman", // 设备名，以 F1n5-M4-P6t- 开头的为需要上传的设备信息
  "lng":121.148272, // 经度
  "lat":30.158372, // 纬度
  "timestamp":1445673908 // 时间戳，精确到秒
}
```

## 用户相关接口

注册:
[/user/register](user_register)

登陆:
[/user/login](user_login)

根据id查询用户
[/user](get_user)

上传宠物蓝牙信息
[/bluetooth](bluetooth)

获取宠物定位信息
[/bluetooth](get_bluetooth)