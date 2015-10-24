# 发布分享

## URL
[http://127.0.0.1/Moment/cnt/doshare][1]

## HTTP请求方式
POST [AJAX]

## 是否登录
是

## 请求实例

    # !!!上传文件，如何传递暂不确定
    {"isPublic":"1","content":"文字内容","imgcount":"3"}

## 请求说明

    isPublic :   是否公开，1公开，0私密
    content  :   分享的文字内容
    imgcount :   上传的图片数目

## 请求结果
### 成功

    {"errcode":"0","errmsg":"ok","sid":"2334"}
    # sid为该分享的id

### 失败

    {"errcode":"400","errmsg":"can't satisfy the request"}
    # 可能有其它错误类型
    # 建议依据errcode判断，输出errmsg

## 其它说明
PHP默认上传文件大小为2M，需要限制上传文件大小或者更改PHP的上传文件大小上限


  [1]: http://127.0.0.1/Moment/cnt/doshare