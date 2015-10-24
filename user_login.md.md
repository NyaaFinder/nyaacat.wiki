### 请求地址
  /user/login

  ### 请求方法
  post

_ ### 请求参数
  |参数|必要|数据类型|描述|
  |---|---|---|---|
  |pet_name|true|string|宠物账号名|
  |password|true|string|密码|

  ### 描述
  登陆接口

  ### 返回结果

  正常返回结果:

  ```json
  {
      is_success: true,
      token: 'xxxxxxxxxxxxxxx'
  }
  ```

  错误返回结果:

  ```json
  {
      error_code: 500,
      message: xxx
  }
  ```