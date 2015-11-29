# 获取最热的分享

## URL
[http://127.0.0.1/Moment/common/hotshare.html][1]

## HTTP请求方式
[AJAX] GET

## 是否登录
否 / 是 均可

## 返回结果

    [{
        "s_id": "37860", // 分享内容的id
        "imgpath": "c24cd76e1ce41366a4bbe8a49b02a028", // 图片存放文件夹名
        "text": "rrsikozq.vj oe", // 分享的文字内容
        "imgs": "c67adbeb52c224764c90fa559f9a7b24.JPG,b03a74e17e6ce9b362e4b10525701eb2.JPG,0281525d250a0a61fb4513b122631bea.JPG", // 分享包含的图片名
        "cTime": "2015-10-23 07:46:45", // 分享发布时间
        "isPublic": "1", // 是否公开，1公开，0私密
        "cmt_count": "512", // 评论总数
        "tb_count": "0", // 点赞总数
        "collected": "0", // 是否收藏，1收藏，0未收藏
        "thumbed": "1" // 是否点赞，1点赞，0未点赞
    }, {
        "s_id": "37855",
        "imgpath": "6c4b761a28b734fe93831e3fb400ce87",
        "text": "xxazmaoqgsbgnpvx.myhrvpd?e,incscsoclwmjmc.olpf",
        "imgs": "c67adbeb52c224764c90fa559f9a7b24.JPG,b03a74e17e6ce9b362e4b10525701eb2.JPG,0281525d250a0a61fb4513b122631bea.JPG",
        "cTime": "2015-10-23 07:46:40",
        "isPublic": "1",
        "cmt_count": "512",
        "tb_count": "0",
        "collected": "0",
        "thumbed": "1"
    },
     ...... // 共10条数据
    ]
    
## 其它说明

> 随机返回1页10条数据
> 30分钟内返回的数据一致

> 游客(未登录用户)访问，提示"登录/注册"
> 登录用户，提示"进入主页"


  [1]: http://127.0.0.1/Moment/common/hotshare.html