# 评论分享/回复评论

## URL
[http://127.0.0.1/Moment/cnt/docomment][1]

## HTTP请求方式
POST [AJAX]

## 是否登录
是

## 请求实例

    {"sid":"2333","content":"评论内容","pid":"0"}

## 请求说明

    sid      :   分享内容的id
    content  :   评论内容
    pid      :   如果是回复，则是'所回复的评论'的id值；如果直接评论分享内容(即为一级评论)，则是0

## 请求结果
### 成功

    {"errcode":"0","errmsg":"ok","cid":"9998"}
    # cid为该评论的id

### 失败

    {"errcode":"404","errmsg":"sid doesn't exist"}
    # 可能有其它错误类型
    # 建议依据errcode判断，输出errmsg

## 其它说明
无


  [1]: http://127.0.0.1/Moment/cnt/docomment