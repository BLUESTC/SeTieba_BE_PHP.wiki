# 回复帖子接口（新建楼）

`/api/replyPost POST`

### 参数

| name | type | require | descrition |
| --- | ---- | ----- | ---- |
| pid | String | true | 帖子id |
| content | String | true | 回复内容 |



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

      "floor":

      {

                    "fid":2,

                    "uid":1,

                    "content":"this is floor one",

                    "pics":null,

                    "at_users":null,

                    "created_at":1448711254,

                    "updated_at":1448711254,

             }

}
```