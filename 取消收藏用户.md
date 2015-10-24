# 取消收藏用户

## URL
[http://127.0.0.1/Moment/fav/cclusr][1]

## HTTP请求方式
POST [AJAX]

## 是否登录
是

## 请求实例
    {"uid":"1234"}

## 请求说明
    uid   :   被收藏用户的id

## 请求结果
### 成功
    {"errcode":"0","errmsg":"ok"}
### 失败
    {"errcode":"404","errmsg":"uid doesn't exist"}
    # 可能有其它错误类型
    # 建议依据errcode判断，输出errmsg

## 其它说明
无


  [1]: http://127.0.0.1/Moment/fav/cclusr