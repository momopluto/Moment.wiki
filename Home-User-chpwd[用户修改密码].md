# 用户修改密码

## URL
[http://127.0.0.1/Moment/myct/chpwd.html][1]

## HTTP请求方式
POST

## 是否登录
是

## 请求实例

    oldpassword = "gkjuwnsg46sdc8ge6sfx2g48e9w6d5qw"
    password    = "sdogoi54swh7rdxfhn7er7we4dfb5cvh"
    repassword  = "sdogoi54swh7rdxfhn7er7we4dfb5cvh"
    verify      = "ab12"

## 请求说明

    oldpassword : 旧密码（前端须md5加密1次）
    password    : 新密码（前端须md5加密1次）
    repassword  : 重复密码（前端须md5加密1次）
    verify      : 验证码

## 请求结果
### 成功

> 提示成功，返回修改密码页面

### 失败

> 提示失败原因，返回修改密码页面

## 其它说明
无


  [1]: http://127.0.0.1/Moment/myct/chpwd.html