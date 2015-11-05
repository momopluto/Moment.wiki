# 获取用户关注的人

## URL
[http://127.0.0.1/Moment/myct/focus.html][1]

## HTTP请求方式
GET / [AJAX] GET

## 是否登录
是

## 返回结果
### GET请求
[http://127.0.0.1/Moment/myct/focus/p/1.html][2]
 1. 分享内容数据(当前页1，JSON格式)

    $list =
    [{
        "focustime": "2015-10-30 03:07:58", // 关注时间
        "user_id": "541", // 被关注者的id
        "username": "User_541", // 被关注者账号(暂作昵称用)
        "reg_time": "2015-10-16 23:17:55", // 被关注者注册时间
        "last_login_time": "2015-11-10 23:17:57", // 被关注者最后登录时间
        "status": "1" // 被关注者账号状态
    }]
    

 2. 总页数

    $totalPages = 1
    

 3. 用户统计信息

    $count = 
    Array
    (
        [focus] => 1 // 关注人数
        [fans] => 2 // 粉丝人数
        [share] => 3 // 分享总条数
    )
    
 4. 图片资源路径

    $picPath = "http://127.0.0.1/Moment/Public/img/1017bfd4673955ffee4641ad3d481b1c/"

 5. 相册内图片名数组

    $pics = 
    Array
    (
        [0] => edcc87ef0656ead7701dd79f3a02feb2.JPG
        [1] => 483895e53695c7ebe6d68961ad97c523.JPG
        [2] => 18eaaaff96c98b1745637c8273c8fc23.JPG
    )
    
### [AJAX] GET请求
[http://127.0.0.1/Moment/myct/focus/p/1.html][3]
 1. 分享内容数据(目标页1，JSON格式)

    $list =
    [{
        "focustime": "2015-10-30 03:07:58", // 关注时间
        "user_id": "541", // 被关注者的id
        "username": "User_541", // 被关注者账号(暂作昵称用)
        "reg_time": "2015-10-16 23:17:55", // 被关注者注册时间
        "last_login_time": "2015-11-10 23:17:57", // 被关注者最后登录时间
        "status": "1" // 被关注者账号状态
    }]

## 其它说明

> 分页显示结果

> 普通GET请求，返回1、2、3、4、5的数据

> AJAX的GET请求，只返回1的数据


  [1]: http://127.0.0.1/Moment/myct/focus.html
  [2]: http://127.0.0.1/Moment/myct/focus/p/1.html
  [3]: http://127.0.0.1/Moment/myct/focus/p/1.html

