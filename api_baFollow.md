# 用户关注贴吧接口

`/api/user/ba POST`

### 参数

| name | type | require | descrition |
| --- | ---- | ----- | ---- |
| ba_id | String | true | 要关注的贴吧id |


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
{"errno":0,"msg":"success"}
```