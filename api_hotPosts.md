# 获取热门帖子

`/api/hotPosts GET`

### 参数

| name | type | require | descrition |
| --- | ---- | ----- | ---- |
| skip | String | false | 翻页选项 |
| limit | String | false | 最大个数 |


### 返回结果  
####fail
```js
{

"errno":1,

"msg":"some error"

}
```
####success
```js
{

         "errno":0,

         "msg":"no error",

         "hotSum":2,

         "posts":[

                   {

                            "pid":1,

                            "uid":1,

                            "title":"what is new???",

                            "subject_id":1,

                            "ba_id":1,

                            "last_comment_at":1448711254,

                            "last_comment_id":1,

                            "created_at":1448711254,

                            "updated_at":1448711254

                   },

                   {

                            "pid":2,

                            "uid":1,

                            "title":"what is new 2???",

                            "subject_id":1,

                            "ba_id":1,

                            "last_comment_at":1448711254,

                            "last_comment_id":1,

                            "created_at":1448711254,

                            "updated_at":1448711254

                   }

         ]

}
```