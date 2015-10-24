# 删除分享

## URL
[http://127.0.0.1/Moment/cnt/delshare][1]

## HTTP请求方式
POST [AJAX]

## 是否登录
是

## 请求实例

    {"sid":"2333"}

## 请求说明

    sid      :   该分享的id
    # 同时删除该分享下的评论和点赞，前端需给出警告

## 请求结果
### 成功

    {"errcode":"0","errmsg":"ok"}

### 失败

    {"errcode":"404","errmsg":"sid doesn't exist"}
    # 可能有其它错误类型
    # 建议依据errcode判断，输出errmsg

## 其它说明
无


  [1]: http://127.0.0.1/Moment/cnt/delshare