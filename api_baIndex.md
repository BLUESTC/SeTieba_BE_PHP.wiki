# 获取用户关注贴吧列表接口

`/api/user/ba GET`

### 参数

| name | type | require | descrition |
| --- | ---- | ----- | ---- |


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
    "errno": 0,
    "msg": "success",
    "bas": [
        {
            "b_id": "1",
            "name": "电子科技大学吧",
            "desc_text": "这是一所搞基大学",
            "pics": null,
            "created_at": "2015-12-04 13:16:01",
            "updated_at": "2015-12-04 13:16:01",
            "pivot": {
                "user_id": "1",
                "ba_id": "1"
            }
        },
        {
            "b_id": "2",
            "name": "川师吧",
            "desc_text": "都是妹子",
            "pics": null,
            "created_at": "2015-12-04 13:22:26",
            "updated_at": "2015-12-04 13:22:26",
            "pivot": {
                "user_id": "1",
                "ba_id": "2"
            }
        }
    ]
}
```