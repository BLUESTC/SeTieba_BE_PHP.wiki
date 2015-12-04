# 用户关注贴吧接口

`/api/user/ba DELETE`

### 参数

| name | type | require | descrition |
| --- | ---- | ----- | ---- |
| ba_id | String | true | 已关注的贴吧id |
| user_id | String | true | 关注者的id |


### 返回结果  
####fail
```js
{

    "errno": 1,

    "msg": "cannot found this collection"

}
```
####success
```js
{"errno":0,"msg":"success"}
```
