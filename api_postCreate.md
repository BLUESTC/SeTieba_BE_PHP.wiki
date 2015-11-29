# 发帖接口

`/api/post/create POST`

### 参数

| name | type | require | descrition |
| --- | ---- | ----- | ---- |
| tile | String | true |  |
| content | String | true |  |
| pics| String | false |  |
| at_users| String | false |  |
| ba_id| String | false |  |
| subject_id| String | false |  |

### 返回结果  
####fail
```js
{

    "errno": 1,

    "msg": "some error"

}
```
####success
```js
{

       "errno":0,

       "msg":"success",

       "pid":1

}
```