# 获取用户自己发布的分享

## URL
[http://127.0.0.1/Moment/myct/share.html][1]

## HTTP请求方式
GET / [AJAX] GET

## 是否登录
是

## 返回结果
### GET请求
[http://127.0.0.1/Moment/myct/share/p/22.html][2]
 1. 分享内容数据(当前页22，JSON格式)

    `$list =`
    `[{`
        `"s_id": "1178574",`
        `"user_id": "541",`
        `"text": "sozfhgqedj hwz",`
        `"imgs": "cxkitzkxumsur.png,",`
        `"ctime": "2015-10-23 17:41:59",`
        `"ispublic": "1",`
        `"cmt_count": "0",`
        `"tb_count": "0"`
    `}, {`
        `"s_id": "1763574",`
        `"user_id": "541",`
        `"text": "sozfhgqedj hwz",`
        `"imgs": "cxkitzkxumsur.png,",`
        `"ctime": "2015-10-23 17:41:59",`
        `"ispublic": "1",`
        `"cmt_count": "0",`
        `"tb_count": "0"`
    `}]`
    

 2. 总页数

    `$totalPages = 615`
    

 3. 用户统计信息

    `$count = `
    `Array`
    `(`
        `[focus] => 1 // 关注人数`
        `[fans] => 107 // 粉丝人数`
        `[share] => 6145 // 分享总条数`
    `)`
    
 4. 图片资源路径

    `$picPath = "http://127.0.0.1/Moment/Public/img/d41d8cd98f00b204e9800998ecf8427e/"`

 5. 相册内图片名数组

    `$pics = `
    `Array`
    `(`
        `[0] => c67adbeb52c224764c90fa559f9a7b24.JPG`
        `[1] => b03a74e17e6ce9b362e4b10525701eb2.JPG`
        `[2] => 0281525d250a0a61fb4513b122631bea.JPG`
    `)`
    
### [AJAX] GET请求
[http://127.0.0.1/Moment/myct/share/p/25.html][3]
 1. 分享内容数据(目标页25，JSON格式)

    `$list =`
    `[{`
        `"s_id": "3128574",`
        `"user_id": "541",`
        `"text": "sozfhgqedj hwz",`
        `"imgs": "cxkitzkxumsur.png,",`
        `"ctime": "2015-10-23 17:41:59",`
        `"ispublic": "1",`
        `"cmt_count": "0",`
        `"tb_count": "0"`
    `}, {`
        `"s_id": "3193574",`
        `"user_id": "541",`
        `"text": "sozfhgqedj hwz",`
        `"imgs": "cxkitzkxumsur.png,",`
        `"ctime": "2015-10-23 17:41:59",`
        `"ispublic": "1",`
        `"cmt_count": "0",`
        `"tb_count": "0"`
    `}]`

## 其它说明

> 分页显示结果

> 普通GET请求，返回1、2、3、4、5的数据

> AJAX的GET请求，只返回1的数据


  [1]: http://127.0.0.1/Moment/myct/share.html
  [2]: http://127.0.0.1/Moment/myct/share/p/22.html
  [3]: http://127.0.0.1/Moment/myct/share/p/25.html