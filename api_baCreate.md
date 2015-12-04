#  建立贴吧接口

`/api/ba POST`

### 参数

| name | type | require | descrition |
| --- | ---- | ----- | ---- |
| name| String | true | |
| desc_text | String | true ||
| pics| String | false | |
### 返回结果  

```js
{
    "errno": 0,
    "msg": "success",
    "ba": {
        "name": "川师吧",
        "desc_text": "都是妹子",
        "pics": null,
        "updated_at": "2015-12-04 13:22:26",
        "created_at": "2015-12-04 13:22:26",
        "b_id": 2
    }
}
```