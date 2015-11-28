# 获取注册用户的首页

## URL
[http://127.0.0.1/Moment/Index/index.html][1]

## HTTP请求方式
GET / [AJAX] GET

## 是否登录
是

## 返回结果
### GET请求
[http://127.0.0.1/Moment/Index/index/p/1.html][2]
 1. 分享内容数据(当前页1，JSON格式)

    $list =
    
    [{
        "s_id": "4170008", // 分享内容的id
        "user_id": "50000", // 分享者用户id
        "imgPath": "334146de1b9346272cb013adf1a35aea", // 图片存放文件夹名
        "text": "testuser_1\u518d\u6765\u4e00\u6761", // 分享的文字内容
        "imgs": "", // 分享包含的图片名 
        "cTime": "2015-11-05 16:07:39", // 分享发布时间
        "ispublic": "1", // 是否公开，1公开，0私密
        "cmt_count": "0", // 评论总数
        "tb_count": "0", // 点赞总数
        "collected": "0" // 是否已收藏分享，1已收藏，0未收藏
    }, {
        "s_id": "4170007",
        "user_id": "50000",
        "imgPath": "334146de1b9346272cb013adf1a35aea",
        "text": "testuser_1\uff0c5\u65e5\u7b2c1\u6761",
        "imgs": "917fc0656152f157b9caf54b981008a6.JPG,2791ff57949ef7ad82774f732c231641.JPG,209e15bf4bd7f566ecc044eb3bdbc9d6.JPG,2ea52aaba728aa74ccbd396ea02c28a9.JPG,dfdbf961524e2606c7b3a2468e1c28b6.JPG,43163cbfe2c1fae28c47b21859f658dc.JPG",
        "cTime": "2015-11-05 16:06:56",
        "ispublic": "1",
        "cmt_count": "0",
        "tb_count": "0",
        "collected": "0"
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
[http://127.0.0.1/Moment/Index/index/p/1.html][3]
 1. 分享内容数据(目标页1，JSON格式)

    [{
        "s_id": "4170008", // 分享内容的id
        "user_id": "50000", // 分享者用户id
        "imgPath": "334146de1b9346272cb013adf1a35aea", // 图片存放文件夹名
        "text": "testuser_1\u518d\u6765\u4e00\u6761", // 分享的文字内容
        "imgs": "", // 分享包含的图片名 
        "cTime": "2015-11-05 16:07:39", // 分享发布时间
        "ispublic": "1", // 是否公开，1公开，0私密
        "cmt_count": "0", // 评论总数
        "tb_count": "0", // 点赞总数
        "collected": "0" // 是否已收藏分享，1已收藏，0未收藏
    }, {
        "s_id": "4170007",
        "user_id": "50000",
        "imgPath": "334146de1b9346272cb013adf1a35aea",
        "text": "testuser_1\uff0c5\u65e5\u7b2c1\u6761",
        "imgs": "917fc0656152f157b9caf54b981008a6.JPG,2791ff57949ef7ad82774f732c231641.JPG,209e15bf4bd7f566ecc044eb3bdbc9d6.JPG",
        "cTime": "2015-11-05 16:06:56",
        "ispublic": "1",
        "cmt_count": "0",
        "tb_count": "0",
        "collected": "0"
    }]

## 其它说明

> 分页显示结果

> 普通GET请求，返回1、2、3、4、5的数据

> AJAX的GET请求，只返回1的数据


  [1]: http://127.0.0.1/Moment/Index/index.html
  [2]: http://127.0.0.1/Moment/Index/index/p/1.html
  [3]: http://127.0.0.1/Moment/Index/index/p/1.html