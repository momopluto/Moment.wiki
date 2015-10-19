标签（空格分隔）： 认证

---

# 注册用户登录
## URL
[http://127.0.0.1/Moment/index.php/Home/User/login.html](http://127.0.0.1/Moment/index.php/Home/User/login.html)
## HTTP请求方式
POST
## 是否登录
否
## 请求实例

    username = "testuser1"
    password = "gkjuwnsg46sdc8ge6sfx2g48e9w6d5qw"
    verify   = "ab12"

## 请求说明

    username : 用户名
    password : 密码（前端须md5加密1次）
    verify   : 验证码

## 请求参数
无

## 请求结果
### 成功
跳转至主页
### 失败
提示失败原因，返回登录页面

## 其它说明
无