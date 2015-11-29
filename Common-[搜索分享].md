# 搜索分享

## URL
[http://127.0.0.1/Moment/common/srh.html][1]

## HTTP请求方式
[AJAX] POST

## 是否登录
是

## 请求实例

    {"key": "tesuser"}

## 请求说明

    key: 待搜索的关键字（目前仅支持单字/词搜索）

## 返回结果
[http://127.0.0.1/Moment/common/srh/p/1.html][2]
(当前页1，JSON格式)

    {
        "result": [{
            "s_id": "4170004", // 分享内容的id
            "user_id": "50001", // 分享者id
            "imgpath": "334146de1b9346272cb013adf1a35aea", // 图片存放文件夹名
            "text": "\u6211\u662ftesuser_2\u53d1\u5e03\u7684\u7b2c2\u6761\u5206\u4eab\u5185\u5bb9", // 分享的文字内容
            "imgs": "5dc261bdc894ae2402a377d9a137e03d.JPG,8dd3222a10c732fdce24d8956f4a5dca.JPG,e95391dbe9c398513c4e6c0cff1091cb.JPG", // 分享包含的图片名
            "cTime": "2015-10-28 22:26:34", // 分享发布时间
            "ispublic": "1", // 是否公开，1公开，0私密
            "cmt_count": "0", // 评论总数
            "tb_count": "0", // 点赞总数
            "collected": "0", // 是否收藏，1收藏，0未收藏
            "thumbed": "1" // 是否点赞，1点赞，0未点赞
        }, {
            "s_id": "4170003",
            "user_id": "50001",
            "imgpath": "334146de1b9346272cb013adf1a35aea",
            "text": "\u6211\u662ftesuser_2\u53d1\u5e03\u7684\u7b2c1\u6761\u5206\u4eab\u5185\u5bb9",
            "imgs": "62d431309bc92f2e3a5227b9860354e4.JPG,111b6d2c73ba8ed4ae09e48514f822b1.JPG,c1ef540e111de98eeca2539f67e286ca.JPG",
            "ctime": "2015-10-28 22:26:30",
            "ispublic": "1",
            "cmt_count": "0",
            "tb_count": "0"
            "collected": "0",
            "thumbed": "1"
        },
        ...
        
        "totalPages": 1 // 总页数
    }

## 其它说明

> 分页显示结果
> 结果显示在当前主页，不跳转


  [1]: http://127.0.0.1/Moment/common/srh.html
  [2]: http://127.0.0.1/Moment/common/srh/p/1.html