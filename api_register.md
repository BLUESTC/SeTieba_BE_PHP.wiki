# 用户注册接口

`/api/register`

### 参数

| name | type | require | descrition |
| --- | ---- | ----- | ---- |
| username | String | true | 用户名 |
| password | String | true | 用户密码 |
| email| String | true | 用户邮箱 |


### 返回结果  
####success
```js
{

    "errno": 1,

    "msg": "sorry,your email has been registered"

}
```
####fail
```js
{

    "errno": 0,

    "msg": "thanks for register in:Yajun Liu"

}
```