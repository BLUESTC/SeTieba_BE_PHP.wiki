# 评论接口

`/api/comFloor POST`

### 参数

| name | type | require | descrition |
| --- | ---- | ----- | ---- |
| fid | String | true | 被评论的楼的ID |
| content | String | true | 评论内容|

### 返回结果  
####fail
```js
{

    "errno": 1,

    "msg": "sorry"

}
```
####success
```js
{

       "errno":0,

       "msg":"success",

       "comment":

       {

              "cid":1,

              "from_id":1,

              "to_id":2,

              "content":"this is a comment",

              "pics":null,

              "at_users":null,

              "created_at":1448711254,

              "updated_at":1448711254

       }

}
```