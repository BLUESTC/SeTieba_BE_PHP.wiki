# 用户登录接口

`/api/auth POST`

### 参数

| name | type | require | descrition |
| --- | ---- | ----- | ---- |
| username | String | true | 用户名 |
| password | String | true | 用户密码 |

### 返回结果  

```js

{
    "errno": 0,
    "msg": "login success",
    "user": {
        "id": "1",
        "name": "Yajun Liu",
        "email": "958132530@qq.com",
        "avatar": null,
        "gender": null,
        "school_id": null,
        "tel": null,
        "birth": null,
        "created_at": "1448780325583",//时间戳
        "updated_at": "1448780325583"
    }
}
```