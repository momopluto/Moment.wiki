# 对分享内容取消点赞

## URL
[http://127.0.0.1/Moment/cnt/cclthumb][1]

## HTTP请求方式
POST

## 是否登录
是

## 请求实例

    {"sid":"2333"}

## 请求说明

    sid   :   分享内容的id

## 请求参数
无
## 请求结果
### 成功

    {"errcode":"0","errmsg":"ok"}

### 失败

    {"errcode":"404","errmsg":"sid doesn't exist"}
    # 可能有其它错误类型
    # 建议依据errcode判断，输出errmsg

## 其它说明
无


  [1]: http://127.0.0.1/Moment/cnt/cclthumb