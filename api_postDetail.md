# 获取帖子详情

`/api/post/{pid}  GET`

### 参数

| name | type | require | descrition |
| --- | ---- | ----- | ---- |
| pid | String | true | 帖子id |


### 返回结果  
####fail
```js
{

    "errno": 1,

    "msg": "error"

}
```
####success
```js
{

         "errno":0,

         "msg":"success",

         "post":{

                   "pid":1,

                   "uid":1,

                   "title":"this is a post",

                   "content":"this is really fun",

                   "pics":null,

                   "subject_id":1,

                   "ba_id":1,

                   "at_users":null,

                   "last_comment_at":1448711254,

                   "last_comment_id":1,

                   "created_at":1448711254,

                   "updated_at":1448711254

         }

}
```