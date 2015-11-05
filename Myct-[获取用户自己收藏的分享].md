# 获取用户自己收藏的分享

## URL
[http://127.0.0.1/Moment/myct/collect.html][1]

## HTTP请求方式
GET / [AJAX] GET

## 是否登录
是

## 返回结果
### GET请求
[http://127.0.0.1/Moment/myct/collect/p/1.html][2]
 1. 分享内容数据(当前页1，JSON格式)

    $list =
    [{
        "collecttime": "2015-10-28 23:05:05", // 收藏时间
        "s_id": "4170002", // 被收藏分享的id
        "user_id": "50000", // 发布该分享者用户id
        "text": "\u6211\u662ftesuser_1\u53d1\u5e03\u7684\u7b2c3\u6761\u5206\u4eab\u5185\u5bb9(\u79c1\u5bc6)", // 分享的文字内容
        "imgs": "34785621c050786e7489f0cf9362c7e5.JPG,56a4439798056350322039727f86eb95.JPG,b05febe22b277525ee1c367efeab97c5.JPG", // 分享包含的图片名
        "cTime": "2015-10-28 22:22:54", // 分享发布时间
        "ispublic": "0", // 分享是否公开，1公开，0私密
        "cmt_count": "0", // 评论总数
        "tb_count": "1", // 点赞总数
        "collected": "1" // 是否已经收藏，1已收藏，0未收藏
    }, {
        "collecttime": "2015-10-28 23:04:50",
        "s_id": "4170000",
        "user_id": "50000",
        "text": "\u6211\u662ftesuser_1\u53d1\u5e03\u7684\u7b2c1\u6761\u5206\u4eab\u5185\u5bb9",
        "imgs": "c67adbeb52c224764c90fa559f9a7b24.JPG,b03a74e17e6ce9b362e4b10525701eb2.JPG,0281525d250a0a61fb4513b122631bea.JPG",
        "cTime": "2015-10-28 22:10:45",
        "ispublic": "1",
        "cmt_count": "0",
        "tb_count": "3",
        "collected": "1"
    }]
    

 2. 总页数

    $totalPages = 1
    

 3. 用户统计信息

    $count = 
    Array
    (
        [focus] => 1 // 关注人数
        [fans] => 2 // 粉丝人数
        [share] => 5 // 分享总条数(含自己发布的私密分享)
    )
    
 4. 图片资源路径

    $picPath = "http://127.0.0.1/Moment/Public/img/"

 5. 点赞榜

    $thumblist = 
    Array
    (
        [all] => Array // 全部点赞榜
            (
                [0] => Array
                    (
                        [s_id] => 15029 // 所属的分享内容的id
                        [user_id] => 823 // 发布者用户id
                        [text] => vumxr // 发布的文字内容
                        [cTime] => 2015-10-23 01:26:14 // 分享发布时间
                        [tb_count] => 8 // 点赞总数
                    )
    
                [1] => Array
                    (
                        [s_id] => 15716
                        [user_id] => 480
                        [text] => wppx l,fwgt,uyrxvpeqaoxdhc.m
                        [cTime] => 2015-10-23 01:37:41
                        [tb_count] => 8
                    )
    
                [2] => Array
                    (
                        [s_id] => 17073
                        [user_id] => 155
                        [text] => tuhmhjn,lst?t
                        [cTime] => 2015-10-23 02:00:18
                        [tb_count] => 8
                    )
    
                [3] => Array
                    (
                        [s_id] => 17314
                        [user_id] => 630
                        [text] => i,rquda,s?hlqdaqume,nplg?khvl?c??xstame
                        [cTime] => 2015-10-23 02:04:19
                        [tb_count] => 8
                    )
    
                [4] => Array
                    (
                        [s_id] => 17651
                        [user_id] => 354
                        [text] => .e?m ..g,bgq djqcoh?.txipftygvard,zajc
                        [cTime] => 2015-10-23 02:09:56
                        [tb_count] => 8
                    )
    
            )
    
        [week] => Array // 上周点赞榜
            (
            )
    
        [today] => Array // 今日点赞榜
            (
            )
    
    )
    
### [AJAX] GET请求
[http://127.0.0.1/Moment/myct/collect/p/1.html][3]
 1. 分享内容数据(目标页1，JSON格式)

    $list =
    [{
        "collecttime": "2015-10-28 23:05:05", // 收藏时间
        "s_id": "4170002", // 被收藏分享的id
        "user_id": "50000", // 发布该分享者用户id
        "text": "\u6211\u662ftesuser_1\u53d1\u5e03\u7684\u7b2c3\u6761\u5206\u4eab\u5185\u5bb9(\u79c1\u5bc6)", // 分享的文字内容
        "imgs": "34785621c050786e7489f0cf9362c7e5.JPG,56a4439798056350322039727f86eb95.JPG,b05febe22b277525ee1c367efeab97c5.JPG", // 分享包含的图片名
        "cTime": "2015-10-28 22:22:54", // 分享发布时间
        "ispublic": "0", // 分享是否公开，1公开，0私密
        "cmt_count": "0", // 评论总数
        "tb_count": "1", // 点赞总数
        "collected": "1" // 是否已经收藏，1已收藏，0未收藏
    }, {
        "collecttime": "2015-10-28 23:04:50",
        "s_id": "4170000",
        "user_id": "50000",
        "text": "\u6211\u662ftesuser_1\u53d1\u5e03\u7684\u7b2c1\u6761\u5206\u4eab\u5185\u5bb9",
        "imgs": "c67adbeb52c224764c90fa559f9a7b24.JPG,b03a74e17e6ce9b362e4b10525701eb2.JPG,0281525d250a0a61fb4513b122631bea.JPG",
        "cTime": "2015-10-28 22:10:45",
        "ispublic": "1",
        "cmt_count": "0",
        "tb_count": "3",
        "collected": "1"
    }]

## 其它说明

> 分页显示结果

> 普通GET请求，返回1、2、3、4、5的数据

> AJAX的GET请求，只返回1的数据


  [1]: http://127.0.0.1/Moment/myct/collect.html
  [2]: http://127.0.0.1/Moment/myct/collect/p/1.html
  [3]: http://127.0.0.1/Moment/myct/collect/p/1.html

