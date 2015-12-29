# 评论分享/回复评论

## URL
[http://127.0.0.1/Moment/cnt/thumb_send][1]

## HTTP请求方式
GET / [AJAX] GET

## 是否登录
是

## 返回结果
### GET请求
[http://127.0.0.1/Moment/cnt/thumb_send/p/22.html][2]
 1. 分享内容数据(当前页22，JSON格式)

    $list =
    [{
        "sh_user_id":"541"
        "s_id": "1178574", // 分享内容的id
        "user_id": "541", // 分享拥有者的id
        "text": "sozfhgqedj hwz", // 分享的文字内容
        "imgs": "cxkitzkxumsur.png", // 分享包含的图片名
        "cTime": "2015-10-23 17:41:59", // 分享发布时间
        "ispublic": "1", // 是否公开，1公开，0私密
        "cmt_count": "0", // 评论总数
        "tb_count": "0", // 点赞总数
        "collected": "0" // 是否已收藏，1已收藏，0未收藏
    }, {
        "sh_user_id":"541"
        "s_id": "1763574",
        "user_id": "541",
        "text": "sozfhgqedj hwz",
        "imgs": "cxkitzkxumsur.png,",
        "cTime": "2015-10-23 17:41:59",
        "ispublic": "1",
        "cmt_count": "0",
        "tb_count": "0", // 点赞总数
        "collected": "1" // 是否已收藏，1已收藏，0未收藏
    }]
    

 2. 总页数

    $totalPages = 615 
    
### [AJAX] GET请求
[http://127.0.0.1/Moment/cnt/thumb_send/p/22.html][3]
 1. 分享内容数据(目标页25，JSON格式)

  $list =
    [{
        "sh_user_id":"541"
        "s_id": "1178574", // 分享内容的id
        "user_id": "541", // 分享拥有者的id
        "text": "sozfhgqedj hwz", // 分享的文字内容
        "imgs": "cxkitzkxumsur.png", // 分享包含的图片名
        "cTime": "2015-10-23 17:41:59", // 分享发布时间
        "ispublic": "1", // 是否公开，1公开，0私密
        "cmt_count": "0", // 评论总数
        "tb_count": "0", // 点赞总数
        "collected": "0" // 是否已收藏，1已收藏，0未收藏
    }, {
        "sh_user_id":"541"
        "s_id": "1763574",
        "user_id": "541",
        "text": "sozfhgqedj hwz",
        "imgs": "cxkitzkxumsur.png,",
        "cTime": "2015-10-23 17:41:59",
        "ispublic": "1",
        "cmt_count": "0",thumb_receive
        "tb_count": "0", // 点赞总数
        "collected": "1" // 是否已收藏，1已收藏，0未收藏
    }]

## 其它说明

> 分页显示结果

> 普通GET请求，返回1、2、3、4、5的数据

> AJAX的GET请求，只返回1的数据
